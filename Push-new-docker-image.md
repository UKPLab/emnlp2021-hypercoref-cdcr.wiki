Runbook for manually creating/pushing a new docker image to dockerhub.

```bash
cd hypercoref
docker login
docker build . -f pipeline.Dockerfile -t mbugert/hypercoref-pipeline:2022-01-23
docker push mbugert/hypercoref-pipeline:2022-01-23
docker tag mbugert/hypercoref-pipeline:2022-01-23 mbugert/hypercoref-pipeline:latest
docker push mbugert/hypercoref-pipeline:latest
docker logout
```