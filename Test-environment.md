# Test Environment

This page describes a common testing environment and how to set it up in order to explore the capabilities of K8PE as they develop, the aim is to create a set of scripts that will build a consistent environment for functional testing.

## Environment Description:
The current development setup is a default [docker-native](https://www.docker.com/kubernetes) deployment with three workloads running. 

Once we've settled on the basics, we'll add configuration scripts and yaml files to the git repo.

## Environment Configuration:
Currently default settings.

## Workload 1:
A Wordpress deployment, configured as per the docker kubernetes [blog](http://collabnix.com/a-first-look-at-kubernetes-integrated-docker-for-mac-platform/)

## Workload 2:
TBD

## Workload 3:
TBD - maybe something explicitly vulnerable to compromise, like an older wordpress installation?