# Imaging Home

Welcome to the Imaging sub-system GitHub Wiki! This page serves as a central hub for important information and repositories. In addtion we will keep development rules and conventions listed here for reference. Let me (vince) or eric know if you have any questions.

## Table of Contents
1. [Introduction](#introduction)
2. [Team Overview](#team-overview)
3. [Key Repositories](#key-repositories)
    - [Competition Software Package](#repository-1)
    - [Development and Deployment Docker](#repository-2)
    - [Simulation and training Docker](#repository-3)
4. [Use Cases](#use-cases)
5. [Getting Started](#getting-started)
6. [Contribution Guidelines](#contribution-guidelines)
7. [Resources](#resources)

## Introduction

Welcome to Imaging, the integral computer vision subsystem that empowers our UAV (Unmanned Aerial Vehicle) with advanced perception capabilities. In the [SUAS (Student Unmanned Aerial Systems) competition](https://suas-competition.org/), we play a pivotal role, engaging in a thrilling challenge that demands precision and innovation – the payload delivery task.

## Team Overview

Welcome to Imaging, the computer vision subsystem responsible for the UAV's perception capabilities. In SUAS, our competition, we compete against other teams in a payload delievery task. Specifcally we will be given a set of waypoints to fly which will then lead into a specified area containing the targets. In addition to the waypoints, teams are also given specific target identifiers which are characteristics unique to each target. Here are the [SUAS 2024 rules](https://static1.squarespace.com/static/5d554e14aaa5e300011a4844/t/65037985fd52061081866123/1694726534579/suas-2023-rules.pdf) for more details regarding this. Almost all of the competition scoring is based on the ability to locate your targets and successfully deliever its associated payload to that target without damage or safety concerns. 

<img src="https://cdn.discordapp.com/attachments/862012350307631104/1100965508003680338/det0.jpg" style=" width:1280px ; height:720px"  >

Imaging plays a critical role in this process as we are tasks with distingishing the target and also finding the location of the target in 3D based on the image in 2D in order to find a reference location to navigate to. The procedure for this was a complete mystery to me when I first joined the team so if you are interested this process primary utilitizes the camera projection matrix which is unique to each camera. Camera calibration will influence that matrix and there are many techniques and procedures for this too.

Alongside this Imaging will also aid in development of a ground station application to meet the nessecary functionality described in the rule set as well. Both software subsystems (GNC & Imaging) will most likely split this responsbility. 

Lastly, Imaging also will be apart of experimental techniques to improve the overall drone performance. This can mean VSLAM to better estimate the drones position in flight or stero vision for obstacle avoidance. 

## Key Repositories

### Competition Software Package

- **uavf_2024:** [[Repository](https://github.com/uci-uav-forge/uavf_2024)]
- **Description:** [The competition python package that will be used during SUAS. This contains both GNC and Imaging code]
- **Use Cases:** [The home for all software development in UAV Forge and a familar package oriented API for specific scripting nessecary to specific needs.]
- **Contributing:** [Link to the repository's contribution guidelines, if applicable.]

### Development and Deployment Docker

- **uavf_software_docker:** [Repository]
- **Description:** [Dockerfiles and images to set up both deployment and development environment. One image is for x86 machines while the other is for our onboard computer using ARM.]
- **Use Cases:** [Environment management and dependency tracking over time to manage changes.]

### Simulation and training Docker

- **uavforge_aws_docker:** [[Repository](https://github.com/uci-uav-forge/uavforge-aws-docker)]
- **Description:** [This repo contains instructions on how to connect to the AWS cloud instance for things like training and simulating.]
- **Use Cases:** [Only for use in the aws cloud instance. This repo can be cloned for docker building on the instance. Its likely that there is already an initalized repo there so git pull for updates.]
- **Contributing:** [Link to the repository's contribution guidelines, if applicable.]

