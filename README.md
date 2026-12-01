# Keskitetty palvelinvalvonta Ansiblella

Ansiblella automatisoitu palvelinvalvontajärjestelmä, joka asentaa ja konfiguroi seuraavat ohjelmat:

- **Prometheus**
- **Node Exporter**
- **Grafana**
- **Alertmanager**

![Grafana Dashboard](grafana.png)

## Tarkoitus ja tavoite

Kun palvelimia on useita, niiden tilan seuraaminen yksitellen on työlästä. Tarkoituksena on tarjota keskitetty ratkaisu, jossa palvelinten mittarit kerätään automaattisesti ja ongelmatilanteista muodostetaan hälytyksiä.

Tavoitteena on automatisoida keskitetyn valvontajärjestelmän asennus ja konfigurointi Ansiblella. Uusien valvontakohteiden lisääminen onnistuu inventaariotiedostoa päivittämällä ja playbookkia suorittamalla.

## Teknologiat

- **Ansible:** asennuksen ja konfiguroinnin automatisointi
- **Prometheus:** mittaritietojen kerääminen ja hälytyssääntöjen arviointi
- **Node Exporter:** Linux-palvelinten mittarit
- **Grafana:** mittaritietojen visualisointi
- **Alertmanager:** Prometheuksen hälytysten vastaanottaminen ja käsittely
- **Debian:** palvelinten käyttöjärjestelmä

## Käyttöönotto

### Vaatimukset

- Ansible asennettuna hallintakoneella
- Debian-pohjaiset palvelimet
- SSH-yhteys hallintakoneelta palvelimille
- sudo- tai root-oikeudet kohdepalvelimille
- Kohdepalvelinten IP-osoitteet
- Verkkoyhteys pakettien asentamista varten

### 1. Kloonaa projekti

Siirry koneellasi siihen kansioon, jonne haluat tiedostojen latautuvan. Linkki tiedostoihin löytyy Github-repositorion `< > Code`-painikkeen takaa. Projektin saa kloonattua esim. HTTPS-linkillä terminaalikomennolla:

```bash
git clone https://github.com/MTSMK/miniprojekti.git
```

### 2. Määritä palvelimet inventaarioon

Valvottavien palvelimien [monitored] ja valvontapalvelimen [monitoring] IP-osoitteet määritellään esimerkkien tilalle tiedostoon `hosts.ini`.

```ini
[monitoring]
monitoring-server ansible_host=example_IP

[monitored]
node-1 ansible_host=example_IP

[all:vars]
ansible_python_interpreter=/usr/bin/python3
```

### 3. Suorita playbook

Playbook ajetaan projektin juurikansiosta komennolla:

```bash
ansible-playbook site.yml -K
```

Jos `hosts.ini`-tiedoston IP-osoitteet on oikein määritelty, ja SSH-oikeudet ovat kunnossa sekä valvovalle että valvottavalle palvelimelle, vaiheiden pitäisi mennä läpi ilman ongelmia.

### 4. Prometheus

#### Targets

Avaa valvovalla palvelimella selain osoitteeseen: **http://localhost:9090/classic/targets** (tai korvaa localhost valvontapalvelimen IP-osoitteella, jos avaat selaimen toiselta koneelta). Sivulle aukeaa suoraan Prometheuksen lista `node`-otsikon alla olevista palvelimista, joita valvotaan. Tilan (state) tulisi olla **"UP"**. Samalle sivulle pääsee ylärivin navigointipalkista: **Status -> Targets**.

#### Alerts

Saman yläpalkin välilehdestä **Alerts** löytyy projektiin kirjattu hälytys. Palkki näkyy vihreänä, jos kaikki on kunnossa, ja punaisena, jos hälytys on päällä.

Hälytyksen tiedot saa näkyviin Alertmanagerista ajamalla valvovan palvelimen terminaaliin komennon (korvaa `localhost` valvontapalvelimen IP-osoitteella, jos et suorita komentoa valvontapalvelimella):

```bash
sudo amtool --alertmanager.url=http://localhost:9093 alert
``` 

Esimerkkitulostus:

```
Alertname     Starts At                Summary                                      State   
InstanceDown  2026-12-01 17:20:25 UTC  Kohdepalvelin <valvottava IP>:9100 on alhaalla  active
```

Alertmanager vastaanottaa Prometheuksen muodostamat hälytykset ja käsittelee niitä määriteltyjen asetusten mukaisesti. Tässä toteutuksessa ulkoisia ilmoituskanavia, kuten sähköpostia, ei ole otettu käyttöön.

### 5. Grafana

Avaa valvovalla palvelimella selain osoitteeseen: **http://localhost:3000/** (tai korvaa localhost valvontapalvelimen IP-osoitteella, jos avaat selaimen toiselta koneelta). Sivulle aukeaa Grafana, eli graafinen käyttöliittymä Prometheuksen datan visualisointiin. Grafanan oletuskäyttäjätunnus ja salasana ovat ensimmäisellä kirjautumisella tavallisesti `admin` ja `admin`. Grafana pyytää vaihtamaan salasanan ensimmäisen kirjautumisen yhteydessä.

1. Avaa sivupalkki vasemman yläkulman hampurilaisvalikosta.
2. Klikkaa **Dashboards** ja valitse listalta **Node Exporter Full**.
3. Avautuva näkymä näyttää visuaalisessa muodossa valvottavilta palvelimilta kerättyä dataa.

Lähtökohtaisesti Ansiblen playbook asettaa arvot oikein, mutta varmista tarvittaessa vasemmasta yläkulmasta seuraavat valinnat:
* **Datasource:** Prometheus
* **Nodename:** valvottavan palvelimesi nimi
* **Instance:** valvottavan palvelimesi IP-osoite

## Arkkitehtuuri

### Järjestelmän rakenne

Järjestelmä koostuu valvontapalvelimesta ja yhdestä tai useammasta valvottavasta palvelimesta.

Valvontapalvelimelle asennetaan:

- Prometheus, joka kerää mittarit ja arvioi hälytyssääntöjä.
- Grafana, visualisoi mittareita.
- Alertmanager, joka vastaanottaa ja käsittelee hälytykset.

Valvottavalle palvelimelle asennetaan:

- Node Exporter, joka tarjoaa mittarit kerättäväksi.

Prometheus hakee mittaritiedot Node Exporterilta säännöllisesti. Grafana käyttää Prometheusta tietolähteenään. Jos Prometheus havaitsee hälytyssäännön mukaisen ongelman, se lähettää hälytyksen Alertmanagerille.

### Ansible-rakenne

Ansible-projekti jakautuu inventaarioon, playbookiin ja rooleihin.

- `hosts.ini`: Määrittelee valvontapalvelimen ja valvottavat palvelimet.

- `site.yml`: Määrittelee, mitkä roolit suoritetaan milläkin palvelinryhmällä.

- `roles`: Sisältää ohjelmistojen asennuksen ja konfigurointiin liittyvät tehtävät. Jokaisella ohjelmistolla on oma roolinsa.

![Ansible-tree](tree.png)

### Konfiguraatiotiedostot

Ohjelmistojen asetukset määritellään erillisissä konfiguraatiotiedostoissa, jotka Ansible lisää palvelimille asennuksen yhteydessä.

Olennaisimmat konfiguraatiotiedostot:

- `roles/prometheus/templates/prometheus.yml.j2`: Määrittää Prometheuksen asetukset ja kohteet sekä yhteyden Alertmanageriin.

- `roles/prometheus/files/alerts.yml`: Sisältää Prometheuksen hälytysasetukset.

- `roles/grafana/files/datasources.yml`: Määrittää Prometheuksen tiedonlähteeksi Grafanalle.

- `roles/grafana/files/dashboards.yml`: Määrittää Grafanan dashboardien automaattisen lataamisen.

- `roles/alertmanager/files/alertmanager.yml`: Määrittää Alertmanagerin hälytysten käsittelyyn liittyvät asetukset.

## Tekijät

Projektin ovat tehneet yhteistyössä Github-käyttäjät **MTSMK** ja **bia062**.

## Lisenssi

[GNU General Public License v3.0](LICENSE)