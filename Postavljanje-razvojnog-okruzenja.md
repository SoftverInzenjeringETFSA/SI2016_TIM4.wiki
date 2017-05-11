- Instalirati IntelliJ v2017.1.2. (JetBrains ima studentsku licencu koja moze posluziti)

- Instalirati mysql server mysql-installer-community-5.7.18.1.msi, koji se hosta na localhost:3306

- Instalirati JDK posljednju verziju Java SE Development Kit 8 Downloads 

- Instalirati NodeJS, posljednja verzija je v6.10.3 

- U my sql serveru je potrebno izvrsiti sljedecu skriptu:
   "CREATE DATABASE IF NOT EXISTS `tim4`;
    create user 'EtfSI2016'@'localhost' identified by '2016SIEtf';
    grant all privileges on tim4.* to 'EtfSI2016'@'localhost' identified by '2016SIEtf';"

-Potrebno je uraditi "npm install" u cmd-u ili preko node terminala na putanji koja vodi do VIK.CLIENT 

-Za pokretanje je potrebno na istoj putanji uraditi "npm start"
