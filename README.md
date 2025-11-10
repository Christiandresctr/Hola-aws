# hola-aws
Proyecto de ejemplo "Hola Mundo" desplegado en AWS Elastic Beanstalk con Docker.

## Instrucciones

### 1. Build local y test
```bash
docker build -t hola-aws:v1 .
docker run -p 3000:3000 hola-aws:v1
