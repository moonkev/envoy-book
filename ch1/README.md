# Build service
docker build -t envoy-hello-service:latest .

# Run service
docker run -d -p 5000:5000 --name hello-service envoy-hello-service:latest

# Run envoy
docker run -d -p 8080:8080 --add-host host.docker.internal:host-gateway --name envoy -v /home/moonkev/projects/envoy-book/envoy.yaml:/etc/envoy/envoy.yaml envoyproxy/envoy:v1.22.0 