This project is a rewrite of the much of the freeciv-web stack into typescript. This is a brief overview of the original and the replacement technologies:

| Current Component |	Original Language | TypeScript Replacement |
| --- | --- | --- |
| Web Server / Metaserver |	Java (Resin/Tomcat) |	NestJS |
| WS to TCP Proxy |	Python (freeciv-proxy) |	ws + Node net |
| Server Launcher	| Python (publite2)	| child_process or zx |
| Game Logic (Engine)	| C (civserver)	| Keep as C (for now) |
