# Deployment guide for Dark Forest system
It is important to mention that all these instances have debian, expect the model which is a PC.

## Table of contents
- [Frontend Deployment](#frontend-deployment)
- [Backend Deployment](#backend-deployment)
- [Database Deployment](#database-deployment)
- [Model Deployment](#model-deployment)
- [Proxy Deployment](#proxy-deployment)

## Frontend Deployment

After successfully creating the instance where the frontend is going to be located the first thing is to run

```bash
sudo apt update
```
and
```bash
sudo apt install git
```

We also will need to install [Nodejs](https://nodejs.org/es/download).

After following the steps for installing Nodejs in the instance the next thing to do is to clone this repository in the instance via https.

```bash
git clone https://github.com/sofia-lpz/tec_final_assessment.git
```

After completing the clone open the directory to the path in which the frontend code is:

```bash
cd tec_final_assessment/frontend/my-app/
```

The next step is to install the dependencies necessary, in our case we used npm.

```bash
npm install
```

After the dependencies are installed we'll run the build for our frontend.

```bash
npm run build
```

In our case this command does not create a directory with static files for the build because of Nextjs.

After the build process is completed without errors we need to start our frontend process.

To do this we are going to use pm2 which is a process manager that can also be used as a load balancer for processes. To install pm2 run the following command:

```bash
npm install -g pm2
```

After it is installed we need to start our process running the next command:

```bash
sudo apt update
```


