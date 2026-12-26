# Multi-Cloud Portal

Replace the three placeholder load balancer URLs in the parent index.html and the home URL in each provider page. The default paths assume each backend serves its provider folder under the web root. If a backend serves its provider folder as the web root, use /index.html instead. Configure listeners, backend targets, health checks and TLS separately; this project contains only static HTML.

Local testing: replace the three href values with aws/index.html, azure/index.html and gcp/index.html respectively, and each Back to Home href with ../index.html. From the project directory run python -m http.server 8080 and open http://localhost:8080/.
