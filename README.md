# Keskitetty palvelinvalvonta Ansiblella

Ansiblella automatisoitu palvelinvalvontajärjestelmä, joka asentaa ja konfiguroi seuraavat ohjelmat:

- Prometheus
- Node Exporter
- Grafana
- Alertmanager

![Grafana dashboard](/miniprojekti/grafana.png)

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

Siirry koneellasi siihen sijaintiin/kansioon, jonne haluat tiedostojen latautuvan. Linkki tiedostoihin löytyy Github-repositorion `< > Code`-nappulan takaa. Projektin saa kloonattua esim. HTTPS-linkillä, eli terminaalikomennolla:

    git clone https://github.com/MTSMK/miniprojekti.git

### 2. Määritä palvelimet inventaarioon

Valvottavien palvelimien [monitored] ja valvovan palvelimen [monitoring] IP-osoite määritellään tiedostoon **hosts.ini** esimerkkien tilalle.

```
[monitoring]
monitoring-server ansible_host=example_ip

[monitored]
node-1 ansible_host=example_ip

[all:vars]
ansible_python_interpreter=/usr/bin/python3
```

### 3. Suorita playbook

Playbook ajetaan samasta kansiosta komennolla:

    ansible-playbook site.yml

Jos hosts.ini-tiedoston IP-osoitteet on oikein määritelty, ja SSH-oikeudet ovat kunnossa sekä valvovalle että valvottavalle palvelimelle, vaiheiden pitäisi mennä läpi ilman ongelmia.

### 4. Prometheus

**Targets**

Avaa valvovalla palvelimella selain osoitteeseen: **http://localhost:9090/classic/targets**. Sivulle aukeaa suoraan Prometheuksen lista node-otsikon alla olevista palvelimista, joita valvotaan. Tilan (state) tulisi olla UP. Samalle sivulle pääsee ylärivin navigointipalkista Status -> Targets.

**Alerts**

Saman yläpalkin välilehdestä Alerts löytyy projektiin kirjattu hälytys. Palkki näkyy vihreänä, jos kaikki on ok ja punaisena, jos hälytys on päällä.

Hälytyksen tiedot saa näkyviin ajamalla valvovan palvelimen terminaaliin komennon: 

    sudo amtool --alertmanager.url=http://localhost:9093 alert 

    
```
Alertname     Starts At                Summary                                      State   
InstanceDown  2026-12-01 17:20:25 UTC  Kohdepalvelin <valvottava IP>:9100 on alhaalla  active
```

Prometheuksella on mahdollista lisätä hälytyksiin esimerkiksi sähköposti-ilmoitus, mutta tässä versiossa sitä ei ole tehty.

### 5. Grafana

Avaa valvovalla palvelimella selain osoitteeseen: **http://localhost:3000/**. Sivulle aukeaa Grafana, eli graafinen käyttöliittymä Prometheuksen datan visualisointiin. Ensimmäisellä kerralla Gradana kysyy käyttäjätunnusta ja salasanaa. Oletuksena molemmat ovat *admin*, joten salasana kannattaa vaihtaa.

Vasemman yläkulman valikosta saa esille sivupalkin. Klikkaamalla Dashboards-otsikkoa aukeaa sivu, jossa on listalla "Node Exporter Full". Klikkaamalla sitä saa auki sivun, joka näyttää visuaalisemmassa muodossa valvottavilta palvelimilta kerättyä dataa. Lähtökohtaisesti ansiblen playbook asettaa arvot oikein, mutta vasemman yläkulman "Datasource" kuuluu olla Prometheus, "Nodename" kuuluu olla valvottavan palvelimesi nimi, "Instance" on valvottavan palvelimesi IP-osoite.

## Projektin arkkitehtuuri

![Project tree](/miniprojekti/tree.png)

## Tekijät

## Lisenssi
