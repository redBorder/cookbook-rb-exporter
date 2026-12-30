cookbook-rb-exporter CHANGELOG
===============

## 1.2.2

  - Miguel Negrón
    - [1551488] Merge pull request #32 from redBorder/improvement/#28001_sbom
  - manegron
    - [12a9eb7] Generate the SBOM and the vulnerability report of each release
    - [a2df617] Make the extracted payload writable before copying it

## 1.2.1

  - manegron
    - [9568b78] Upload cookbook only if opscode-erchef is active

## 1.2.0

 - Akira Garcia
    - [a751f88] remove daemonize option
    - [b4f0be3] updating spec changelog
    - [a295d5b] moving to systemctl with instances

## 1.1.3

  - Alejandro Guzmán
    - [d41f486] feature/#24176 fix rb-exporter config delete path

## 1.1.2

  - jnavarrorb
    - [f67ed01] Remove executable permissions on non-executable files

## 1.1.1

  - nilsver
    - [8bc3737] remove flush cache

## 1.1.0

  - Rafael Gomez
    - [4d6c187] Update rsyslog configuration to use dynamic cdomain for log forwarding

## 1.0.1

  - nilsver
    - [eef90e4] only restart rb-exporter on configuration change

## 1.0.0

  - manegron
    - [50d2b13] change interface location

## 0.3.1

  - Pedro Lima
    - [f9f540b] bugfix #19113 rb-exporter service don't restart/reload when configuration change (table exporter in sensor ips-proxy) restart with chef

## 0.3.0

- Nils Verschaeve
  - [6746f86f691590af4beea327b92fb92d7aab2989] Add sampling rate

## 0.2.1

  - Miguel Negrón
    - [599d31c] Add pre and postun to clean the cookbook

## 0.2.0

  - David Vanhoucke
    - [462f9cc] add method to activate the split of the traffic through logstash

## 0.1.0

  - David Vanhoucke
    - [c1ee0f3] fix netflow v5
    - [4a06b54] add subnet to observation id filters

## 0.0.2

  - Miguel Negrón
    - [fbd52b1] add gemfile for testing
    - [883358a] lint resources
    - [1901f86] lint recipes
    - [1366184] lint providers
    - [e5d4e06] Update README.md
    - [f5eef36] Update rpm.yml
    - [12f3b09] Update metadata.rb

0.0.1
-----
- [dvanhoucke]
  - First cookbook version
