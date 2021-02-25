After the function code was modified, please go to `src/setup/deployment/raw-code/producer-consumer/go1.x/vhive` and run `make build_and_push`. This will push the new container image to DockerHub.

After the tool code was modified, please commit and push your development branch. The GitHub pipeline will automatically update the `deployment` branch upon a successful run.