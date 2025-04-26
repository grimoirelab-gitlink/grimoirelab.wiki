

---

# Technical Manual for Adding Gitlink Platform Support to GrimoireLab 

In this manual, we will introduce how to deploy support for the Gitlink platform. We will also share our working approach and specific methods, which can serve as a reference for developers who wish to add support for other open-source community platforms.

Of course, our deployment method is for reference only. You can also refer to other deployment methods of GrimoireLab to achieve this.


## Table of Contents

1. [Adding a New Backend to GrimoireLab](#adding-a-new-backend-to-grimoirelab)
2. [Fully Using Docker Compose for Construction](#fully-using-docker-compose-for-construction)

---

## I. Adding a New Backend to GrimoireLab

To enable GrimoireLab to support a new community platform, we need to develop two components among many: Perceval and ELK, which are responsible for data acquisition and data storage, respectively. Thanks to the modular development approach of Perceval and ELK, we only need to develop an independent Backend part for each and install them in the deployment environment (Docker container or locally, depending on your GrimoireLab deployment method) in the form of pip packages, and they will be recognized by the platform.

Finally, you only need to modify `setup.cfg` and `project.json` to implement the functionality.
## II. Fully Using Docker Compose for Construction

### 1. Starting GrimoireLab with Docker Compose
(verified by ubuntu22.04, with root user)
```bash
$ cd /root
$ cd grimoirelab/docker-compose
$ docker-compose up -d
$ docker ps
```

### 2. Installing Support within grimoirelab/grimoirelab

#### 2.1 Query the Container ID Corresponding to grimoirelab/grimoirelab:latest
Assuming the query results in d3297b046532.
```bash
$ docker exec -it d3297b046532 ./bin/bash
```



#### 2.2 Install perceval-gitlink

```bash
$ cd /root/repos
$ mkdir perceval-gitlink
$ cd perceval-gitlink
$ git clone https://github.com/grimoirelab-gitlink/perceval-gitlink.git
$ cd perceval-gitlink
$ pip install .
```

#### 2.3 Install elk-gitlink

```bash
$ cd /root/repos
$ mkdir elk-gitlink
$ cd elk-gitlink
$ git clone https://github.com/grimoirelab-gitlink/elk-gitlink.git
$ cd elk-gitlink
$ pip install .
```

#### 2.4 Check if Installation is Successful

```bash
$ pip list
```

Output should include:

```
grimoire-elk-gitlink 0.1.0
perceval-gitlink 0.1.0
```

### 3. Restart
After updating setup.cfg and project.json, please restart Docker Compose.

Note: Do not use docker-compose up -d, as this will reset Docker Compose.
```bash
$ docker-compose restart
```

---

