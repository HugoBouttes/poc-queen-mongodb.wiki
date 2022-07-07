# Plan de test

## Pour l'API Spring Data avec mode update 

* Configuration standard API :  2,5 vCPU / 12 go de ram
* Configuration standard BDD : 2 vCPU / 8 go de ram
* Volumétrie forte -> 50k SU
* Volumétrie faible -> 1M SU

* Pente avant et après : 20 minutes


------
## Volumétrie faible 

### Tir de calibrage à 1 VU par heure 
* Plage de tir : 14h22 -> 17h02 | 01/07/2022
* Grafana : https://grafana-demoqueenmongo.dev.insee.io/d/XKhgaUpik/k6-load-testing-results-by-groups?orgId=1&from=1656678000000&to=1656684300000
* MongoDB : https://grafana-demoqueenmongo.dev.insee.io/d/GIwjS63nz/mongodb?orgId=1&from=1656678000000&to=1656684300000
* JVM Micrometer : https://grafana-demoqueenmongo.dev.insee.io/d/TVQjSe37z/jvm-micrometer?orgId=1&from=1656678000000&to=1656684300000
* Script :  https://raw.githubusercontent.com/BouttesINSEE/poc-queen-mongodb/main/Scripts/script1-test.js
* Observations : 

### Tir à 50 Vus par heure 
* Plage de tir : 17h40 -> 19h20 | 01/07/2022
* Grafana : https://grafana-demoqueenmongo.dev.insee.io/d/XKhgaUpik/k6-load-testing-results-by-groups?orgId=1&from=1656690000000&to=1656696300000
* MongoDB : https://grafana-demoqueenmongo.dev.insee.io/d/GIwjS63nz/mongodb?orgId=1&from=1656690000000&to=1656696300000
* JVM Micrometer : https://grafana-demoqueenmongo.dev.insee.io/d/TVQjSe37z/jvm-micrometer?orgId=1&from=1656690000000&to=1656696300000
* Script :  https://raw.githubusercontent.com/BouttesINSEE/poc-queen-mongodb/main/Scripts/script2.js
* Observations : 
### Tir à 85 Vus par heure 
* Plage de tir : 13h25 -> 15h05 | 04/07/2022
* Grafana : https://grafana-demoqueenmongo.dev.insee.io/d/XKhgaUpik/k6-load-testing-results-by-groups?orgId=1&from=1656933600000&to=1656940200000
* MongoDB : https://grafana-demoqueenmongo.dev.insee.io/d/GIwjS63nz/mongodb?orgId=1&from=1656933600000&to=1656940200000
* JVM Micrometer : https://grafana-demoqueenmongo.dev.insee.io/d/TVQjSe37z/jvm-micrometer?orgId=1&from=1656933600000&to=1656940200000
* Script :  https://raw.githubusercontent.com/BouttesINSEE/poc-queen-mongodb/main/Scripts/script3.js
* Observations : 
### Tir à 167 Vus par heure 
* Plage de tir : 15h45 -> 17h30 | 04/07/2022
* Grafana : https://grafana-demoqueenmongo.dev.insee.io/d/XKhgaUpik/k6-load-testing-results-by-groups?orgId=1&from=1656942300000&to=1656948600000
* MongoDB : https://grafana-demoqueenmongo.dev.insee.io/d/GIwjS63nz/mongodb?orgId=1&from=1656942300000&to=1656948600000
* JVM Micrometer : https://grafana-demoqueenmongo.dev.insee.io/d/TVQjSe37z/jvm-micrometer?orgId=1&from=1656942300000&to=1656948600000
* Script :  https://raw.githubusercontent.com/BouttesINSEE/poc-queen-mongodb/main/Scripts/script4.js
* Observations : 
### Tir à 334 Vus par heure 
* Plage de tir : 17h35 -> 19h15 | 04/07/2022
* Grafana : https://grafana-demoqueenmongo.dev.insee.io/d/XKhgaUpik/k6-load-testing-results-by-groups?orgId=1&from=1656948600000&to=1656954900000
* MongoDB : https://grafana-demoqueenmongo.dev.insee.io/d/GIwjS63nz/mongodb?orgId=1&from=1656948600000&to=1656954900000
* JVM Micrometer : https://grafana-demoqueenmongo.dev.insee.io/d/TVQjSe37z/jvm-micrometer?orgId=1&from=1656948600000&to=1656954900000
* Script :  https://raw.githubusercontent.com/BouttesINSEE/poc-queen-mongodb/main/Scripts/script5.js
* Observations : 
### Tir à 500 Vus par heure (échec)
* Plage de tir : 19h20 -> 21h00 | 04/07/2022
* Grafana : https://grafana-demoqueenmongo.dev.insee.io/d/XKhgaUpik/k6-load-testing-results-by-groups?orgId=1&from=1656954900000&to=1656961200000
* Script : https://raw.githubusercontent.com/BouttesINSEE/poc-queen-mongodb/main/Scripts/script6.js 
* Observations : 

### Tir à 500 Vus par heure 
* Plage de tir : 9h30 -> 11h10 | 05/07/2022
* Grafana : https://grafana-demoqueenmongo.dev.insee.io/d/XKhgaUpik/k6-load-testing-results-by-groups?orgId=1&from=1657006200000&to=1657012500000
* MongoDB : https://grafana-demoqueenmongo.dev.insee.io/d/GIwjS63nz/mongodb?orgId=1&from=1657006200000&to=1657012500000
* JVM Micrometer : https://grafana-demoqueenmongo.dev.insee.io/d/TVQjSe37z/jvm-micrometer?orgId=1&from=1657006200000&to=1657012500000
* Script : https://raw.githubusercontent.com/BouttesINSEE/poc-queen-mongodb/main/Scripts/script6.js 
* Observations : 
------

## Volumétrie forte

### Tir de calibrage à 1 VU par heure | Volumétrie forte
* Plage de tir : 12h45 -> 14h25 | 05/07/2022   
* Grafana : https://grafana-demoqueenmongo.dev.insee.io/d/XKhgaUpik/k6-load-testing-results-by-groups?orgId=1&from=1657017840000&to=1657023900000
* MongoDB : https://grafana-demoqueenmongo.dev.insee.io/d/GIwjS63nz/mongodb?orgId=1&from=1657017840000&to=1657023900000
* JVM Micrometer : https://grafana-demoqueenmongo.dev.insee.io/d/TVQjSe37z/jvm-micrometer?orgId=1&from=1657017840000&to=1657023900000
* Script :  https://raw.githubusercontent.com/BouttesINSEE/poc-queen-mongodb/main/Scripts/script1-test.js
* Observations : 

### Tir à 50 Vus par heure 
* Plage de tir : 14h25 -> 16h05 | 05/07/2022
* Grafana : https://grafana-demoqueenmongo.dev.insee.io/d/XKhgaUpik/k6-load-testing-results-by-groups?orgId=1&from=1657023960000&to=1657030080000
* MongoDB : https://grafana-demoqueenmongo.dev.insee.io/d/GIwjS63nz/mongodb?orgId=1&from=1657023960000&to=1657030080000
* JVM Micrometer : https://grafana-demoqueenmongo.dev.insee.io/d/TVQjSe37z/jvm-micrometer?orgId=1&from=1657023960000&to=1657030080000
* Script :  https://raw.githubusercontent.com/BouttesINSEE/poc-queen-mongodb/main/Scripts/script2.js
* Observations : 
### Tir à 85 Vus par heure 
* Plage de tir : 16h10 -> 17h50 | 07/07/2022
* Grafana : https://grafana-demoqueenmongo.dev.insee.io/d/XKhgaUpik/k6-load-testing-results-by-groups?orgId=1&from=1657030200000&to=1657036380000
* MongoDB : https://grafana-demoqueenmongo.dev.insee.io/d/GIwjS63nz/mongodb?orgId=1&from=1657030200000&to=1657036380000
* JVM Micrometer : https://grafana-demoqueenmongo.dev.insee.io/d/TVQjSe37z/jvm-micrometer?orgId=1&from=1657030200000&to=1657036380000
* Script :  https://raw.githubusercontent.com/BouttesINSEE/poc-queen-mongodb/main/Scripts/script3.js
* Observations : 
### Tir à 167 Vus par heure 
* Plage de tir : 17h55 -> 18h35 | 07/07/2022
* Grafana : https://grafana-demoqueenmongo.dev.insee.io/d/XKhgaUpik/k6-load-testing-results-by-groups?orgId=1&from=1657036500000&to=1657042800000
* MongoDB : https://grafana-demoqueenmongo.dev.insee.io/d/GIwjS63nz/mongodb?orgId=1&from=1657036500000&to=1657042800000
* JVM Micrometer : https://grafana-demoqueenmongo.dev.insee.io/d/TVQjSe37z/jvm-micrometer?orgId=1&from=1657036500000&to=1657042800000
* Script :  https://raw.githubusercontent.com/BouttesINSEE/poc-queen-mongodb/main/Scripts/script4.js
* Observations : 
### Tir à 334 Vus par heure (échec) 
* Plage de tir : 18h40 -> 21h20 | 07/07/2022
* Grafana : https://grafana-demoqueenmongo.dev.insee.io/d/XKhgaUpik/k6-load-testing-results-by-groups?orgId=1&from=1657039200000&to=1657049100000
* Script :  https://raw.githubusercontent.com/BouttesINSEE/poc-queen-mongodb/main/Scripts/script5.js
* Observations : 

### Tir à 334 Vus par heure 
* Plage de tir : 9h17 -> 10h57 | 08/07/2022
* Grafana : https://grafana-demoqueenmongo.dev.insee.io/d/XKhgaUpik/k6-load-testing-results-by-groups?orgId=1&from=1657039200000&to=1657049100000
* MongoDB : https://grafana-demoqueenmongo.dev.insee.io/d/GIwjS63nz/mongodb?orgId=1&from=1657039200000&to=1657049100000
* JVM Micrometer : https://grafana-demoqueenmongo.dev.insee.io/d/TVQjSe37z/jvm-micrometer?orgId=1&from=1657039200000&to=1657049100000
* Script :  https://raw.githubusercontent.com/BouttesINSEE/poc-queen-mongodb/main/Scripts/script5.js
* Observations : 

### Tir à 500 Vus par heure 
* Plage de tir : 21h25 -> 23h05 | 05/07/2022
* Grafana : https://grafana-demoqueenmongo.dev.insee.io/d/XKhgaUpik/k6-load-testing-results-by-groups?orgId=1&from=1657113900000&to=1657120200000
* MongoDB : https://grafana-demoqueenmongo.dev.insee.io/d/GIwjS63nz/mongodb?orgId=1&from=1657049100000&to=1657120200000
* JVM Micrometer : https://grafana-demoqueenmongo.dev.insee.io/d/TVQjSe37z/jvm-micrometer?orgId=1&from=1657049100000&to=1657120200000
* Script :  https://raw.githubusercontent.com/BouttesINSEE/poc-queen-mongodb/main/Scripts/script6.js
* Observations : 


### Tir à 1000 Vus par heure 
* Plage de tir : 11h40 -> 13h20 | 06/07/2022
* Grafana : https://grafana-demoqueenmongo.dev.insee.io/d/XKhgaUpik/k6-load-testing-results-by-groups?orgId=1&from=1657100100000&to=1657106100000
* MongoDB : https://grafana-demoqueenmongo.dev.insee.io/d/GIwjS63nz/mongodb?orgId=1&from=1657100100000&to=1657106100000
* JVM Micrometer : https://grafana-demoqueenmongo.dev.insee.io/d/TVQjSe37z/jvm-micrometer?orgId=1&from=1657100100000&to=1657106100000
* Script :  https://raw.githubusercontent.com/BouttesINSEE/poc-queen-mongodb/main/Scripts/script7.js
* Observations : Des trous dans les VUS et des temps de réponses dépassant les deux secondes !

### Tir à 1200 Vus par heure 
* Plage de tir : 15h25 -> 17h05 | 06/07/2022
* Grafana : https://grafana-demoqueenmongo.dev.insee.io/d/XKhgaUpik/k6-load-testing-results-by-groups?orgId=1&from=1657113900000&to=1657119900000
* MongoDB : https://grafana-demoqueenmongo.dev.insee.io/d/GIwjS63nz/mongodb?orgId=1&from=1657113900000&to=1657119900000
* JVM Micrometer : https://grafana-demoqueenmongo.dev.insee.io/d/TVQjSe37z/jvm-micrometer?orgId=1&from=1657113900000&to=1657119900000
* Script :  https://raw.githubusercontent.com/BouttesINSEE/poc-queen-mongodb/main/Scripts/script8.js
* Observations : Des trous dans les VUS et des temps de réponses dépassant les deux secondes !
