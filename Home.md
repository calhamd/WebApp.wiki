GCE setup:
1) install docker and gcloud
2) gcloud auth login
3) WORKAROUND: gcloud auth application-default login
4) docker-machine create --driver google --google-project calhamdowerwebapp --google-machine-type f1-micro --google-machine-image https://www.googleapis.com/compute/v1/projects/ubuntu-os-cloud/global/images/ubuntu-1804-bionic-v20180617 vm01
5) docker-machine ssh vm01
6) sudo usermod -a -G docker $USER
7) docker swarm init
8)