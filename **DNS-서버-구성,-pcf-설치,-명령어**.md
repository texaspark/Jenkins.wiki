Internal DNS 172.16.30.251 

SSH Port Forwarding 10.40.42.38:9994


/ect/bind 폴더에 

named.conf.local 파일

// Do any local configuration here

// Consider adding the 1918 zones here, if they are not used in our organization

//include "/etc/bind/zones.rfc1918;


zone  "cfpush.net". {

type master;

file "/etc/bind/zones/db.cfpush.net";

};


zone  "pcf.sec.co.kr"  {

type master;

file "/ect/bind/zone/db.pcf.sec.co.kr";

};


/etc/bind/zones 폴더에 

db.16.172 파일

;

;BIND reverse data file for local loopback interface

;

$TTL 604800

@ IN SOA localhost. root.localhost.(

      1 ; Serial

604800 ; Refresh

  86400 ; Retry

2419200 ; Expire

604800) ; Negative Cache TTL

;

@ IN NS localhost.

1.0.0 IN PTR localhost.


db.cfpush.net 파일

;

;BIND data file for local loopvack interface

;

$TTL 604800

@ IN SOA ns1.cfpush.net. root.cfpush.net. (

        2 ; Serial

604800 ; Refresh

  86400 ; Retry

2419200 ; Expire

  604800  ; Negative Cashe TTL

;

@ IN NS ns1.cfpush.net.

@ IN A 172.16.30.251

@ IN AAAA ::1


ops IN A 172.16.30.250

ns1 IN A 172.16.30.251


git IN A 172.16.31.90

jenkins IN A 172.16.31.91

nexus IN A 172.16.31.92

repo1 IN A 172.16.31.93


*.system IN A 172.16.30.100

*.apps IN A 172.16.30.100


*.tcp IN A 172.16.30.240



db.pcf.sec.co.kr 파일

;

; BIND data file for local loopback interface

;

$TTL 604800

@ IN SOA ns1.pcf.sec.co.kr. root.pcf.sec.co.kr. (

2 ; Serial

604800 ; Refresh

  86400 ; Retry

2419200 ; Expire

  604800 ) ; Negative Cashe TTL

;

@ IN NS ns1.pcf.sec.co.r. 

@ IN A 172.16.30.251

@ IN AAAA ::1


ns1 IN A 172.16.30.251


vxrail IN A 172.16.20.10


loginsight IN A 172.16.20.18

psc IN A 172.16.20.19

vc IN A 172.16.20.20


esxi01 IN A 172.16.20.21

esxi02 IN A 172.16.20.22

esxi03 IN A 172.16.20.23

esxi04 IN A 172.16.20.24



**네트워크 아댑터 구성**

Ops Manager 네트워크 아댑터1 : Service.vlan.30(VMware HCIA distributed Switch)

Vcenter server appliace 네트워크 아댑터1: vcenter server network-d9e939f-d511-4fec-a94c-7860f3e7eca(VMware HCIA distributed Switch)

Vcenter server platform services controller 네트워크 아댑터1: vcenter server network-d9e939f-d511-4fec-a94c-7860f3e7eca(VMware HCIa distributed Switch)

DC01(Domain Controller) 네트워크 아댑터1 (window server): Service.vlan..31(VMware HCIA distriuted Switch)

DNS-Ububtu16.04 네트워크 아댑터1: Service.vlan.30(VMware HCIA distributed Switch)

TS(10.40.42.39) 네트워크 아댑터1: Service.vlan.10(VMware HCIA distributed Switch)

네트워크 아댑터2: Managment.vlan.20

VPN(NAT_Routing 10.40.42.38) 네트워크 아댑터1: Service.vlan.30

네트워크 아댑터2: Management.vlan.20

네트워크 아댑터3: Service.vlan.31

네트워크 아댑터4: Service.vlan.10

Gitlab, Nexus, Jenkins  네트워크 아댑터1 

Service.vlan.31


**Vcenter Network 구성**

vc.pcf.sec.co.kr

MARVIN-Datacenter

VMware HCIA Distributed Switch

VMware HCIA Dist-DVUplinks-24

포트- VLAN ID : 

호스트:

-Management Network-9d9e939f-d511-4fec-a94c-7f860f3e7ca

-Management.Vlan20

-MARVIN Management- 9d9e939f-d511-4fec-a94c-7f860f3e7ca

-Service.vlan.10

-Service.vlan.30

포트- VLAN 유형: VLAN, VLAN ID : 30

가상시스템:

호스트:

-Service.vlan.31

-vCenter Server Network-9d9e939f-d511-4fec-a94c-7f860f3e7ca

-Virtual SAN-9d9e939f-d511-4fec-a94c-7f860f3e7ca

-vSphere vMotion-9d9e939f-d511-4fec-a94c-7f860f3e7ca

분산포트그룹생성 

Vlan 유형


Vcenter Data Store 구성

vc.pcf.sec.co.kr

MARVIN-Datacenter

-MARVIN-Virtual-SAN-Datastore-9d9e939f-d511-4fec-a94c-7f860f3e7ca

-QCFVR162452001-04-01-service-datastore1

-QCFVR162452001-04-02-service-datastore1

-QCFVR162452001-04-03-service-datastore1

-QCFVR162452001-04-04-service-datastore1


-----------------------------------------

Ops Manager Director

-Vcenter config

Vcenter host 172.16.20.20

VCenter username

administrator@vsphere.local

VCenter password

Dlsvmfk!23

Datacenter name

MARVIN-Datacenter

Thin

Ephemeral Datastore Names

MARVIN-Virtual-SAN-Datastore-d9e939f-d51-4fec-a94c-7f860f3e7eca

Persistent Datastore Names

상동


아래부분은 활성화 안되어 있음

Pcf_vms

VM Folder

Template Folder

Pcf_templates

Disk path folder

Pcf_disk


-Director config

Ntp 172.16.31.2

Enable VM Resurrector Plugin 체크

Enable Post Deploy Scripts 체크

계속비어있음

Internal

Internal

Director Workers 5


-Create Availability zones

GTC-AZ

Name: GTC-AZ

Cluster: MARVIN-Virtual-SAN-Cluster-9d9e939fd511-4fec-a94-7f860f3e7eca

Resource pool 비어있음


-Create Networks

Enable icmp checks 에 체크 

Networks

VLAN-30

Name: VLAN-30

Service network 체크안함

Subnets

Vsphere network name

Service.vlan.30

CIDR

172.16.30.0/24

172.16.30.1-172.16.30.10,172.16.30.250-172.16.30.255

DNS

172.16.30.251

Gateway

172.16.30.1

Availlability Zones

GTC-AZ 에 체크되어 있음


VLAN-31

Service.vlan.31

CIDR

172.16.31.0/24

Reserved IP ranges

172.16.31.1-172.16.31.100

DNS

172.16.30.251

Gateway

172.16.31.1

Availability zones

GTC-AZ에 체크되어 있음


-Asign AZs and Neworks

Sigleton Availability zone 

GTC-AZ

Nework

VLAN-30

-Security

Use default BOSH password 체크

-Resource Config

Ops manager director 

Instance Automatic:1 

Persistent Disk type: Automatic50Gb

vm type : xlage disk(cpu:4 ram:16GB, disk 128gb)

Master compilantion job 

Instances 6 

Persistent dis type: none

VM type:

Automatic: large.cpu(cpu:4, ram:4gb,disk:16gb)

------------------------------------------

Pivotal elestic runtime

-Assing AZs and Neworks

AZ and Network Assignments

Place sigleton job in GTC-AZ

Balance other jobs in GTC-AZ

Network

VLAN-30


-Domains

System.cfpush.net

Apps.cfpush.net


-Networking

Router IPs 비어있음

SSH Proxy IPs 비어있음

HAProxy IPs 172.16.30.100

TCP Router IPs 비어있음

Select one of the following point of-entry options

Forward SSL to HA Proxy. Like fist option

Request Max Buffer Size

16384

Disavle SSL cerficate verification for this enviromemt 에 체크 되어있음

Enable zipkin tracing headers on the router에 체크되어 있음 

Enable route servies에 체크되어 있음

Loggregator Port 비어있음

Appplications Subnet

10.254.0.0/22

Application Network Maximum Transmission(MTU) 1450

Router Timeout to Backends 900

Load Balance Unhealthy threshold 0

Load Balancer Healthy Treshold 20

Router Ma Idle Keepalive connections 0

Enable TCP requests to your ......

Select this option if you prefer to enavle TCP routing at a later time에 체크 

-Application Containers

Enavle custom uildpacks 에 체크

Alow SSH access to app containers 에 체크

Enavle SSH when an app is created 에 체크

Docker Images disk-cleanup Scheduling on Cell VMs

Clean up disk-space once threshold is reached 에 체크

Threshold of Disk-Used(MB)

10240

Max Inflight Container Start

200

-Application Developer Controls

Maximum File upload size 1024

Default App Memory(mb) 1024

Default app memory quota per org 10240

Maximum disk quota per app 2048

Default disk quota per app(mb) 1024

Default service instances quota per org 100

-Application Security groups 

Type x to acknowledge that you understand this message

  x

-Authentication and Enterprise SSO

Internal UAA (provided by Elastic Runtime;configure...)

Minimum Password Length 0

Minimum Uppercase Characters  ... 0

Minimum Lowercase Characters ... 0

Minimum Numberical Digits.... 0

Minimum Special Characters... 0

Maximum Password Entry.. 5

Apps Manager Access Token Life 1209600

Apps Manager Refresh Token life 1209600

Cloud Foundry CLI Access Token 7200

Cloud Foundry CLI Refresh Token 1209600

Customize Username lavel 

Email

Customize Password

Password

Proxy IPs Regular Expression

10\.\d{1,3}\.\d{1,3}\.\d{1,3}|192\.168\.d{1,3}\.\d{1,3}|169\.254\.\d{1,3}|127\.\d{1,3}\.\d{1,3}\.\d{1,3}|172\.1[6-9]{1}\.\d{1,3}\.\d{1,3}|172\.2[0-9]{1}\.\d{1,3}\.\d{1,3}|172\.3[0-1]{1}\.d{1,3}\.\d{1,3}

-Database

Internal Database - MySQL(preferred for complete high-availability)

-Internal MySQL

Replication canary time period 30

Replication canary read delay 20

E-mail address 

Coh@cfpush.net

Automated Backups Configuration

Disable automated backups of mysql에 체크

Server activity logging

Enavle server activity logging 에 체크

Event types

connect,query

Load balancer healthy threshold 0

Load balancer unhealthy threshold 0

-File Storage

Internal WebDAV(provided by Elastic Rumtime)선택

-System Logging

Enable Cloud Controller security event logging에 체크

세칸 비어있고

Syslog Drain buffer Size

10000

-Custom Bvranding

다 비어있음

-Apps Manager

Enable Invitations 에 체크 되어있음

Supported currencies as jason

{"usd":"$","eur":"영국화폐단위표시"}

Marketplace

Link text

Marketplace

URL

/marketplace

Link text

Docs

URL

http://docs.pivotal/pivotalcf/getstarted/pcf-docs.html

Tools

Link text

Tools

URL

/tools

-Email Notification 

다 비워있고, 

SMTP Authentication Mechanism

Plain

-Restore CCDB Encryption Key

Cloud Controller DB Encryption key

Secret (그레이빛으로 활성화 안되있음)

-Smoke test

Temporay org and space (..)에 선택 되어있음

-Advanced Features

Cell Memory, Cell Disk 둘다 비어있고

Whitelist for non-RFC-1918 private networks

allow 10.0.0.0/8;,allow 172.16.0.0/12;,allow

CF CLI Connection Timeout

30

BETA: Enablig the Container-to-Container network will allow ......

Disable에 체크

BETA Enabling CF API Rate Limiting will...

Disable에 체크

BETA Enabling NFSv3 volume services...

Enable에 체크

Etcd Heartbeat interval 50

Etcd Election timeout 1000

-Errands 

모두 off

-Resource Config


-Stemcell

Cf requires BOSH stemcell version 3363 ubuntu-trusty

----------------------------------------

PCF Runtime for windows

-Assign AZ and Networks

AZ and Network Assignments

Place singleton job in 

GTC-AZ 에 체크

Balance other jobs in

GTC-AZ에 체크

Network

VLAN-30

-Application Containers 

Segment Name 에 비어있음

-AdvancedFeatures

Cell memory capacity 비어있음

Cell Disk Capacity 비어있음

-Errands

Install HWC Vuildpack Errand

Default(When Changed)

-Resource config

Widows diego cell , instance1, VM type: automatic :xlarge disk(cpu:4, ram:16gb, disk:128gb)

Install HwC Buildpack Errandm, instance Automatic:1, VM type:automatic:large disk (cpu:2, ram:8GB, disk:64gb)

-Stemcell

P-windows-runtime required BOSH stemcell version 1056 windows 2012R2

using bosh-stemcell-1056.0-vsphere-esxi-windows012R2-go_agent.tgz

---------------------------------------

Spring Cloud Services

-Assign AZs and Networks

Place single jovs in

GTC-AZ 체크

Balance other jobs in

GTC-AZ 체크

Network

VLAN-30

-Spring Cloud Services configuration

Service instance limit

100

두 칸 비어있고

Do not validate that SSL certificates are properly configured 체크

-Errands

Broker Deployer

Default(When Changed)

Broker Registrar

Default(When Changed)

Smoke Tests

Default(When Changed)

Pre-Delete Errands

Broker Deregistrar

Default(On)

-Resource Config 

Automatic 1 , Automatic:nano (cpu:1, ram:512mb, disk 8gb) 

4칸 모두 동일 함

-Stemcell

p-spring-cloud-services requires BOSH stemcell version 3363 ubuntu-trusty

Using bosh-stemcell-3363.24-vsphere-esxi-ubuntu-tusty-go_agent.tgz

-----------------------------------------

RabbitMQ

-Assign AZs and networks

AZ and netwok assignments

Place singleton jobs in

GTC-AZ에 체크

Balance other jobs in

GTC-AZ에 체크

Network

VLAN-30

Srvice Network

VLAN-31

-RabbitMQ cluster configuration

RabbitMQ admin user credentials

admin

패스워드 설정

RabbitMQ plugins

rabbitmq_management에 체크 되어 있음

RabbitMQ cluster HAproxy ports

15672, 5672, 5671, 8883, 61613, 61614, 15674

RabbitMQ server RSA cerfiicate

Cerfificate PEM

Private Key PEM

-Networking

다 비어 있음

-RabbitMQ Policy

Select the networ partition behavior of the RabbiMQ cluster

Pause_minority

-Syslog 

비어있음

-Dadicated instanc:Single node plan

Service plan configurtion

Enable this plan에 체크

Service instance quota 

0

Plan name

solo

Plan description

Single node RabbitMQ dedicated instance

Plan features

RabitMQ 3.6.9

RabbitMQ VM Type

large disk(cpu:2, ram:8gb, disk:64gb)

Persistent disk type

75GB

AZ placement

GTC-AZ에 체크

-Dedicated Instance:Global Settings

Global service plan configuration

Service instance quota

20

-Errands

전체 다 Default

-Resource Config

전체다 automatic

-Stemcell

P-rabbitmq requires BOSH stemcell version 3363.24 ubuntu-trusty

Using bosh-stemcell-3363.24-vsphere-esxi-ubuntu-tusty-go_agent.tgz

------------------------------------------

Redis

-AZ and Network Assignment

GTC-AZ

GTC-AZ

Network

VLAN-30

Service Network

VLAN-31

-Shared-VM plan 

Redis instance memory limit

512MB

Redis service instance limit 

5

-On-Demand service setting

 20

-----------------------------------------

Log Search

-AZ and Network Assignments

GTC-AZ

GTC-AZ

Network

VLAN-30

-Settings 

Log retention period (day)

7

NATS Credentials for the OpsManager Director 

nats 

패스워드 설정

max queue lenth(min:1000)

1000000

-Experimental

-Experimental - Firehose

Firehose ingestor event types

CounterEvent

ValueMetric

Error

세곳에 체크 되어 있음

-Errands 

다 

Default

-Resource config

Automatic

-stemcell

P-logsearch requires BOSH stemcell version 3363 ubuntu-trusty

Using bosh-stemcell-3363.24-vsphere-esxi-ubuntu-tusty-go_agent.tgz

--------------------------------------

JMX Bridge

-AZ and Network Assignments

GTC-AZ

GTC-AZ

Network

VLAN-30

-JMX Provider

JMX Provider credentials

admin

********

NAT Support

Disable 체크

Enable Security Logging 체크

SSL Cerfificate

Certificate PEM

Private Key PEM

-Errands

Defaul(When Changed)

-Resource config

Instances: Automatic: 1 : 세칸다 해당

PERSISTENT Disk TYPE: Automatic 1 GB 위부터 두 칸만

VM Type

Automatic: medium (cpu:2, ram 4gb, disk 8gb) 세칸다 해당

-Stemcell

P-metrics requires BOSH stemcell version 3363 ubuntu-trusty

Using bosh-stemcell-3363.24-vsphere-esxi-ubuntu-tusty-go_agent.tgz

----------------------------------------

Metrics

-AZ and Network Assignments

GTC-AZ

GTC-AZ

Network

VLAN-30

-MySQL Alerts 

MySQL Alerting for component issues

-Email

admin@cfpush.net

-Data Store

MySQL Logqueue Count(min:1)

2

Elasticsearch Logqueue Count (min:1)

4

Ingestor Count(min:1)

4

-Errands

Post-Deploy Errands

Remove Legacy PCF Metrics CF Resources. Errand 

Default (When Changed)

아래 3개 더 다 Default(When Changed) 

Pre-Delete  Errands

Remove PCF Metrics 1.3 CF Resources

Defalt(on)

-Resource Config

Automatic:1, 4, 3, 2, 1, 1, 1, 1, 1, 1, 1, 1, 1)

PERSISTENT DISK TYPE

Automatic: 10GB, 100GB, 100GB

VM type

Auto large, Auto xlarge, Auto Xlarge, Auto mediumdisk, Auto small disk, Auto medium disk, Auto small, Auto small, Auto medium, Auto medium, Auto medium, Auto medium, Auto medium

-Stemcell

apm requires BOSH stemcell version 3363 ubuntu-trusty

Using bosh-stemcell-3363.24-vsphere-esxi-ubuntu-tusty-go_agent.tgz

-----------------------------------------

MySQL for PCF

-AZ and Network Assignments

GTC-AZ

GTC-AZ

Network

VLAN-30

-Service Plans

100mb

500mb

-proxy

Proxy IPs 비어있고

Binding Credentials HOst 비어있고

Load Balancer Unhealthy Threshold

0

Load Balancer Health Threshold

0

-MySQL Server Configuration

Disable reverse DNS looups 체크

Read-only user password

secret

MySQL Start Timeout (min:1, max:1200)

60

Cluster Probe Timeout

10

Enable large indices 체크

Enable replication debug logging 체크

Server Activity Logging

Enale server activity logging 체크

Event types

connect,query

-Backups

Disable Backups 체크

No Backups 체크

-Advanced Options

Optional Proections

Enable optional protections 체크

Prevent node auto re-join 체크

Enable replicaton canary 체크

Replication canary time period

30

Replicaton canary read delay

20

E-mail address

admin@cfpush.ent

Quota Enforcer Frequency

30

Metrics Polling Interval

30

-Errands

Default(When Changed) 

Default(When Changed)

Default(on)

Reaource config

INSTANCES

Automatics:3,0,2,1,2,1,1,1,1,1

PERSISTENT Disk TYPE

Automatics: 100GB, 200GB

VM TYPE

Auto lage disk, Auto micro ram, Auto small disk, Auto micro, Auto small disk, Auto small, Auto small, Auto micro, Auto small, Auto small

-Stemcell

apm requires BOSH stemcell version 3363 ubuntu-trusty

Using bosh-stemcell-3363.24-vsphere-esxi-ubuntu-tusty-go_agent.tgz

------------------------------------------

Crunchy PostgreSQL On Demand Managed Service

-AZ and Network Assignment

GTC-AZ

GTC-AZ

Network

VLAN-30

Service Network

VLAN-31

-Global Properties

consul-server VM type

small(cpu:1, ram:2gb, disk:8gb)


consul-server disk type

5gb


Postgresql-haproxy VM ype

small(cpu:1, ram:1gb, disk: 8gb)


Postgresql-haproxy disk type

5gb


Smoke-tests VM type

micor(cpu:1, ram:1gb, disk: 8gb)


Smoke-tests disk type

1gb


Availability Zone(s)

GTC-AZ


-Small Plan Properties

Database server VM type for small plan

micro(cpu1, ram:1gb, disk 8gb)

Database server disk type small plan

1GB

-Medium Plan Properties

Database server VM type for medium plan

smail.disk(cpu:1, ram:2gb, disk 16gb)

Database server disk type for medium plan

10GB

-Larege Plan Properties

Database server VM type for large plan

medium.disk(cpu:2, ram:4gb, disk 32gb)

Database server disk type for medium plan

20GB

-Extra-Larege Plan Properties

Database server VM type for extra-large plan

xlarge(cpu:4, ram:16b, disk 32gb)

Database server disk type for medium plan

50GB

-Errands 

Broker Registar

Off

Acceptance Tests

Off

-Resource Config

Instance Aautomatic1, Automatic1, Automatic1

PERSIT Disk Type

Automatic 1GB

VM TYPE

Automatic: micro(cpu:1. Ram:1gb)

두 줄,  더 반복

-Stemcell

Crunchy-postgresql-on-demand requires BOSH stemcell version 3363 ubuntu-trusty

Using bosh-stemcell-3363.24-vsphere-esxi-ubuntu-tusty-go_agent.tgz

------------------------------------------

PCF Log in as Admin User 패스워드 

Elastic Runtime>Credentials>UAA>Admin Credentials


Creating and Deleting users

cf create-user parker park7143

cf delete-user parker


View the orgs belonging to an account 

cf orgs

View all users in an org by roll

cf org-users Dell

Assign an org role to a user

cf set-org-role parker Dell OrgManager

Remove an org role from user

cf unset-org-role parker Dell OrgManager


View the spaces in an org

cf spaces 

View all users in a spaces by role

cf space-users Dell Dev

Assign a space role to a user

cf set-space-role parker Dell Dev SpaceAuditor

Remove a space role from a user

cf unset-space-role parker Dell Dev SpaceAuditor

----------------------------------------

윈도우 도스창에서 콘테이너 앱으로 접속

cf ssh appname

Ex) cf ssh factory


Ops Manager에서 관리 VM 접속

bosh ssh vCenter 상에서 이름(name) 

Ex) bosh ssh router/0


Ops Manager에서

watch cf app appname (확인필요!!!)

Ex) watch cf app factory

----------------------------------------

Bluemix 빌드팩

Https://developer.ibm.com/kr/cloud/bluexim/2017/02/06/bluemix-cloud-foundry-buildpack/


Cloud Foundry Documentation

Working with Custom Buildpacks

Docs.cloudfoundry.org/buildpacks/custom.html


Buildpack Packager

Https://github.com/cloudfoundry/buildpack-packager

-----------------------------------------

-PCF Metrix - App 개별 성능모니터링

Container, Network 모니터링, logs

개별 Container 통합 모니터링은 추후 버전에


-Log Search - ELK, PaaS 데쉬보드

logsearch.system.cfpush.net

Ops Manager/Log Search/Credentials/Kibana/Kibana Credential로 로그인

---------------------------------------

무중단 배포(Blue-green)

1.fmb server의 login.jsp에서 backgroud color 변경후 신규 war 작성

2.fmb server 초기 페이지를 Auto-Refresh로 계속 확인  

3.변경된 fmb_20170623-green.war파일을 다른 이름으로 배포함

cf push fmb-server-green -p .\fmb_20170623-green.war -n fmb-server-green

4.변경된 Green 버전 동작 확인: fmb-server-green.apps.cfpush.net

5.Blue-green 배포: 변경된 Green 버전에 Blue 버전과 동일한 Routing을 Mappping 함.

cf map-route fmb-server-green apps.cfpush.net --hostname fmb-server

6.Blue 버전에 mapping routing을 제거하여  green 버전으로 서비스전환.

cf upmap-route fmb-server apps.cfpush.net --hostname fmb-server

7.FMB app auto-refresh로 정상확인 필요

8.Blue 버전 중단 및 Green 버전 라우팅 제거

cf stop fmb-server

cf unmap-route fmb-server-green apps.cfpush.net --hostname fmb-server-green

-----------------------------------------

c1oudc0w

ssh vcap@172.16.30.11

bosh ssh

bosh status

