# Agent guidance

- This repository packages a legacy Python 2.7 AWS Lambda runtime in a container; `DockerFile`, `bootstrap`, `function.py`, and `build_docker_image.sh` define the flow.
- Python 2.7 and the documented AWS runtime are obsolete. Do not modernize runtime/image versions or alter the Lambda handler contract without an explicit request.
- `build_docker_image.sh` logs into ECR and pushes an image: never run it unless explicitly authorized. Do not run Docker as a routine check.
- Avoid AWS account IDs, credentials, or registry secrets in source. No test suite is configured; inspect shell/Python changes without publishing images.
