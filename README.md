<div align="center">
  <img src=".assets/banner.png" width="100%" alt="webserv banner" />

  <p>
    <b>A non-blocking HTTP/1.1 server written in C++98, config-driven like NGINX, with static files, CGI, uploads, and multiple virtual hosts.</b>
  </p>

  <p>
    <a href="https://42lausanne.ch"><img src="https://img.shields.io/badge/42-Lausanne-000000?style=for-the-badge&logo=42&logoColor=white" alt="42 Lausanne" /></a>
    <img src="https://img.shields.io/badge/C%2B%2B98-00599C?style=for-the-badge&logo=cplusplus&logoColor=white" alt="C++98" />
    <img src="https://img.shields.io/badge/Norminette-passing-2ea44f?style=for-the-badge" alt="Norm passing" />
    <img src="https://img.shields.io/badge/grade-100%2F100-5ec8c5?style=for-the-badge" alt="Grade 100/100" />
  </p>

  <p>
    <img src="https://img.shields.io/badge/-Overview-2b3137?style=flat-square" alt="Overview" />
    <img src="https://img.shields.io/badge/-Highlights-2b3137?style=flat-square" alt="Highlights" />
    <img src="https://img.shields.io/badge/-Build%20%26%20Usage-2b3137?style=flat-square" alt="Build & Usage" />
    <img src="https://img.shields.io/badge/-Design%20Notes-2b3137?style=flat-square" alt="Design Notes" />
    <img src="https://img.shields.io/badge/-Project%20Structure-2b3137?style=flat-square" alt="Project Structure" />
    <img src="https://img.shields.io/badge/-Function%20Reference-2b3137?style=flat-square" alt="Function Reference" />
    <img src="https://img.shields.io/badge/-Result-2b3137?style=flat-square" alt="Result" />
  </p>
</div>

<img src=".assets/divider.png" width="100%" alt="" />

<a name="overview"></a>
<h2 align="center">Overview</h2>

<div align="center">

`webserv` is an HTTP server built from raw sockets, configured through an NGINX-style
config file rather than hardcoded behavior: multiple virtual servers, each with its own
port, routes, allowed methods, custom error pages, and optional CGI or upload handling.
No thread ever blocks on a client: every socket is non-blocking, and a single `select()`
call multiplexes reads and writes across every connection the server is currently handling.

The interesting part isn't serving a static file, it's staying correct under partial reads,
slow clients, and a CGI script that has to be spawned, fed its input, and reaped without
ever blocking the rest of the server.

**[Read the full subject](WEBSERV.pdf)**

</div>

<img src=".assets/divider.png" width="100%" alt="" />

<a name="highlights"></a>
<h2 align="center">Highlights</h2>

- **One `select()` call drives the entire server.** Every client and listening socket is registered in the same `fd_set` pair; the subject explicitly forbids checking `errno` after a `recv`/`send` that wasn't preceded by `select()` reporting that fd as ready.
- **Configuration is parsed from a real NGINX-like grammar, not hardcoded.** `ConfigParser` tokenizes and parses nested `server { location { ... } }` blocks into `ServerConfig`/`LocationConfig` structs, supporting multiple virtual servers on different ports from a single config file.
- **Three virtual servers demonstrate three different jobs.** A static documentation site, an API server with Python CGI scripts, file uploads, and DELETE support, and a minimal server with a URL redirect.
- **CGI scripts run through a real fork/execve, with a proper environment.** `CGIHandler` builds the standard CGI meta-variables (`REQUEST_METHOD`, `PATH_INFO`, `CONTENT_LENGTH`, ...) and pipes the request body to the script's stdin, exactly like a production server would.
- **HTTP parsing is a dedicated stage, separate from routing.** `HTTPParser` turns raw bytes into a structured `Request`; `RequestHandler` only ever operates on that structured form, never on partially-received raw socket data.
- **Every response goes through the same builder, whether static, CGI, or an error.** `ResponseBuilder` assembles headers and body consistently, so a 404 page and a CGI script's output are serialized through identical code.
- **Seven HTTP methods are recognized, not just GET/POST/DELETE.** `HTTPCommon` defines `GET`, `POST`, `PUT`, `DELETE`, `HEAD`, `OPTIONS`, and `PATCH`, with real MIME-type detection (`httpGetMimeType`) driving the `Content-Type` header on every static response.
- **A Python test suite exercises the server end-to-end.** `tests/test_webserv.py` runs real socket-level requests against all three virtual servers (static routing, CGI, uploads, redirects, chunked encoding) rather than relying on manual `curl` checks alone.

<img src=".assets/divider.png" width="100%" alt="" />

<a name="build--usage"></a>
<h2 align="center">Build & Usage</h2>

```bash
make        # builds webserv
make clean  # removes object files
make fclean # removes object files and the webserv binary
make re     # fclean + all
```

```bash
./webserv config/server.conf
curl http://localhost:8080/
curl http://localhost:8081/scripts/hello.py
```

```bash
python3 tests/test_webserv.py --verbose  # server must already be running
```

A config file declares one or more virtual servers:

```text
server {
    listen 127.0.0.1:8080;
    server_name localhost;
    max_body_size 1000000;
    root www/server1;
    error_page 404 ./errors/404.html;

    location / {
        allowed_methods GET;
        index website.html;
        autoindex off;
    }
}
```

<img src=".assets/divider.png" width="100%" alt="" />

<a name="design-notes"></a>
<h2 align="center">Design Notes</h2>

Most of the subject's real constraints are about never blocking and never trusting
a single `read()` to return a complete request.

> [!NOTE]
> **A request can arrive in more than one `recv()` call.** The HTTP parser has to handle a request body split across multiple reads, including a chunked transfer-encoded body, rather than assuming one `recv()` equals one full request.

> [!IMPORTANT]
> **CGI execution can't be allowed to stall the rest of the server.** The script runs in a forked child with its own pipes for stdin/stdout; the parent keeps servicing every other socket through `select()` while the CGI process runs, and reaps it once its output is fully read.

> [!TIP]
> **Location blocks resolve independently of their server block.** A request's URI is matched against the most specific `location` prefix inside the request's virtual server, so `/scripts` on the API server can allow `POST` and CGI while `/` on the same server only allows `GET`.

> [!WARNING]
> **`max_body_size` and `allowed_methods` are enforced before the request reaches its handler.** A request exceeding the configured body size or using a method not listed for its location is rejected with `413` or `405` up front, rather than letting the file handler or CGI handler discover the problem later.

<img src=".assets/divider.png" width="100%" alt="" />

<a name="project-structure"></a>
<h2 align="center">Project Structure</h2>

```text
WEBSERV/
├── webserv.cpp                # Entry point: load config, run the server
├── inc/ & src/
│   ├── ASocket / SocketServer / SocketClient   # Socket lifecycle, listen and accept
│   ├── server                                  # The select() event loop
│   ├── Config / ConfigParser                   # NGINX-style config file parsing
│   ├── Request / HTTPParser                     # Raw bytes to a structured request
│   ├── Response / HTTPSerializer / ResponseBuilder  # Structured response to raw bytes
│   ├── RequestHandler                           # Routes a request to static/CGI/upload
│   ├── FileHandler                              # Static file reads, directory listing
│   ├── CGIHandler                               # fork/execve CGI execution
│   └── Exceptions / HTTPCommon                  # Shared error types and constants
├── config/server.conf          # Example 3-virtual-server configuration
├── www/                        # Document roots for each virtual server
│   ├── server1/                # Static documentation site
│   ├── server2/                # API server: Python CGI, uploads, DELETE
│   └── server3/                # Minimal server with a redirect
├── tests/                       # Python test scripts against a running server
├── Makefile                     # all / clean / fclean / re
└── WEBSERV.pdf                  # Subject
```

<img src=".assets/divider.png" width="100%" alt="" />

<a name="function-reference"></a>
<h2 align="center">Function Reference</h2>

<table width="100%">
<tr><th width="26%">Component</th><th>Purpose<img src=".assets/spacer.png" width="900" height="1" alt="" /></th></tr>
<tr><td colspan="2" align="right"><img src=".assets/badges/sockets.png" height="22" alt="Sockets & Server Loop" /></td></tr>
<tr><td align="center"><a href="inc/SocketServer.hpp"><code>SocketServer</code></a></td><td>Creates, binds, and listens on a non-blocking server socket</td></tr>
<tr><td align="center"><a href="inc/SocketClient.hpp"><code>SocketClient</code></a></td><td>Represents one accepted connection and its in-flight request/response state</td></tr>
<tr><td align="center"><a href="src/server.cpp"><code>runServer</code></a></td><td>The <code>select()</code> loop multiplexing every socket's reads and writes</td></tr>

<tr><td colspan="2" align="right"><img src=".assets/badges/config.png" height="22" alt="Configuration" /></td></tr>
<tr><td align="center"><a href="inc/Config.hpp"><code>ConfigParser::parse</code></a></td><td>Parses the config file into a list of <code>ServerConfig</code> structs</td></tr>
<tr><td align="center"><a href="inc/Config.hpp"><code>ServerConfig</code></a> / <a href="inc/Config.hpp"><code>LocationConfig</code></a></td><td>Hold one virtual server's and one route's settings</td></tr>

<tr><td colspan="2" align="right"><img src=".assets/badges/http.png" height="22" alt="HTTP Parsing & Serialization" /></td></tr>
<tr><td align="center"><a href="inc/HTTPParser.hpp"><code>HTTPParser</code></a></td><td>Turns raw socket bytes into a structured <code>Request</code></td></tr>
<tr><td align="center"><a href="inc/HTTPSerializer.hpp"><code>HTTPSerializer</code></a></td><td>Turns a structured <code>Response</code> back into raw HTTP bytes</td></tr>
<tr><td align="center"><a href="inc/ResponseBuilder.hpp"><code>ResponseBuilder</code></a></td><td>Assembles a <code>Response</code> for static files, CGI output, or errors</td></tr>
<tr><td align="center"><a href="inc/HTTPCommon.hpp"><code>httpGetMimeType</code></a> / <a href="inc/HTTPCommon.hpp"><code>httpStatusCodeToMessage</code></a></td><td>Resolve a file's <code>Content-Type</code> and a status code's reason phrase</td></tr>

<tr><td colspan="2" align="right"><img src=".assets/badges/handling.png" height="22" alt="Request Handling & CGI" /></td></tr>
<tr><td align="center"><a href="inc/RequestHandler.hpp"><code>RequestHandler</code></a></td><td>Routes a parsed request to the static, upload, or CGI path</td></tr>
<tr><td align="center"><a href="inc/FileHandler.hpp"><code>FileHandler</code></a></td><td>Reads static files and generates directory listings</td></tr>
<tr><td align="center"><a href="inc/CGIHandler.hpp"><code>CGIHandler::execute</code></a></td><td>Forks, sets up the CGI environment, and executes the script</td></tr>
</table>

<img src=".assets/divider.png" width="100%" alt="" />

<a name="skills-developed"></a>
<h2 align="center">Skills Developed</h2>

<table width="100%">
<tr><th>Learning Outcome<img src=".assets/spacer.png" width="900" height="1" alt="" /></th><th width="28%">Piscine Skill Area</th></tr>
<tr><td>Non-blocking I/O multiplexing with select()</td><td align="center">Unix</td></tr>
<tr><td>Implementing HTTP/1.1 parsing and serialization from the RFC</td><td align="center">Algorithms & AI</td></tr>
<tr><td>Writing a configuration file parser for a real, nested grammar</td><td align="center">Rigor</td></tr>
<tr><td>Running external processes safely from a server (CGI)</td><td align="center">Unix</td></tr>
</table>

<img src=".assets/divider.png" width="100%" alt="" />

<a name="result"></a>
<h2 align="center">Result</h2>

<div align="center">
  <img src=".assets/100.png" alt="webserv grade" width="220px" />
  <br/>
  <sup><i>Validated on April 6, 2026 · Team project with Isaiah Robinson (<a href="https://github.com/isaiahrbs">@isaiahrbs</a>)</i></sup>
</div>

<img src=".assets/divider.png" width="100%" alt="" />

<div align="center">

<sub>42 Lausanne · Common Core</sub>

</div>
