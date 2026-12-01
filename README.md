# Keskitetty palvelinvalvonta Ansiblella

Ansiblella automatisoitu palvelinvalvontajärjestelmä, joka asentaa ja konfiguroi seuraavat ohjelmat:

- Prometheus
- Node Exporter
- Grafana
- Alertmanager

## Tarkoitus ja tavoite

Kun palvelimia on useita, niiden tilan seuraaminen yksitellen on työlästä. Tarkoituksena on tarjota keskitetty ratkaisu, jossa palvelinten mittarit kerätään automaattisesti ja ongelmatilanteista muodostetaan hälytyksiä.

Tavoitteena on, että uuden valvontajärjestelmän lisääminen onnistuu päivittämällä Ansible-inventaario ja ajamalla playbook.

## Teknologiat

- Ansible: asennuksen ja konfiguroinnin automatisointi
- Prometheus: mittaritietojen kerääminen ja hälytyssääntöjen arviointi
- Node Exporter: Linux-palvelinten mittarit
- Grafana: mittaritietojen visualisointi
- Alertmanager: Prometheuksen hälytysten vastaanottaminen ja käsittely
- Debian: palvelinten käyttöjärjestelmä

## Arkkitehtuuri

Valvontapalvelimelle asennetaan Prometheus, Grafana ja Alertmanager. Valvottaville palvelimille asennetaan Node Exporter.

Prometheus kerää mittarit Node Exporterilta. Grafana käyttää Prometheusta tietolähteenä. Kun Prometheus havaitsee hälytyssäännön mukaisen ongelman, se lähettää hälytyksen Alertmanagerille.

## Käyttöönotto

### Vaatimukset

- Ansible asennettuna hallintakoneella
- Debian-pohjaiset palvelimet
- SSH-yhteys hallintakoneelta palvelimille
- sudo- tai root-oikeudet kohdepalvelimille
- Kohdepalvelinten ip-osoitteet
- Verkkoyhteys pakettien asentamista varten

### 1. Kloonaa projekti

### 2. Määritä palvelimet inventaarioon

hosts.ini

```
[monitoring]
monitoring-server ansible_host=example_ip

[monitored]
node-1 ansible_host=example_ip

[all:vars]
ansible_python_interpreter=/usr/bin/python3
```

### 3. Suorita playbook

### 4. dasdasdsa

## Projekti arkkitehtuuri

## Tekijät

## Lisenssi
