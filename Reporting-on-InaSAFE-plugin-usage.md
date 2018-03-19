# How to report on InaSAFE user stats

**Note:** this requires access to the logs on the QGIS plugins server.

If you copy the files locally to your machine you can install geoip like this on MacOS:

```
brew install geoip
brew install geoipupldate
```


## On QGIS.org server:

```
cd ~
mkdir logs
cd logs
sudo  cat /var/log/apache2/plugins.qgis.org/access.log | grep inasafe > inasafe.log
cat inasafe.log | grep "Mozilla\/5.0 QGIS" | awk '{ print $7 " " $1 }' | sort | grep -v static | grep -v search | grep download | grep -v most | grep -v tags | grep -v user | grep -v images | grep -v html > inasafe.txt
```

This will create two files:

``~/logs/inasafe.log`` - all htaccess entries relating to InaSAFE
``~/logs/inasafe.txt`` - a filtered list from non-bots (actually only requests from QGIS plugin manager) and organised to be in the format:

```
/plugins/inasafe/version/3.2.4/download/ 85.XXX.XXX.XXX
/plugins/inasafe/version/3.2.4/download/ 85.XXX.XXX.XXX
/plugins/inasafe/version/3.2.4/download/ 85.XXX.XXX.XXX
```

The filtered list can be used to produce a countries ISO code list using geoip:

```
for IP in `cat inasafe.txt | awk '{print $2}' | sort | uniq`; do geoiplookup $IP; done | awk '{print $4}' | sed 's/,//g' | sort | uniq
```

To produce a count of unique countries:

```
for IP in `cat inasafe.txt | awk '{print $2}' | sort | uniq`; do geoiplookup $IP; done | awk '{print $4}' | sed 's/,//g' | sort | uniq | wc -l
```

To produce a count of unique IP addresses:

```
for IP in `cat inasafe.txt | awk '{print $2}' | sort | uniq`; do geoiplookup $IP; done | sort | wc -l
```

To produce a count per country:

```
for IP in `cat inasafe.txt | awk '{print $2}' | sort | uniq`; do geoiplookup $IP; done | sort | awk '{print $4}' | sed 's/,//g'| uniq -c | sort -n
```

Final report above will produce output like this:

```
   1 AD
   1 AM
   1 AP
   1 BS
   1 CF
   1 CY
   1 DJ
   1 DM
   1 ER
   1 GA
   1 GN
   1 GY
   1 IS
   1 KG
   1 KM
   1 KN
   1 LC
   1 MR
   1 OM
   1 TO
   1 WS
   2 BB
   2 BY
   2 GE
   2 GP
   2 HN
   2 IP
   2 IQ
   2 KW
   2 LB
   2 LV
   2 ME
   2 PG
   2 PS
   2 RW
   2 SB
   2 SO
   2 SS
   2 UZ
   2 VC
   3 BN
   3 BT
   3 CU
   3 HK
   3 JO
   3 KZ
   3 LT
   3 ML
   3 MT
   3 PY
   3 SD
   3 TL
   4 BJ
   4 LY
   4 MK
   4 MZ
   4 SY
   4 SZ
   4 VU
   5 AF
   5 AL
   5 AZ
   5 FI
   5 RE
   6 CD
   6 CG
   6 CV
   6 EG
   6 IL
   6 NE
   7 JM
   7 SC
   7 SL
   8 DO
   8 EU
   8 IE
   8 SK
   9 CK
   9 PR
   9 TN
   9 YE
  10 BO
  10 LU
  10 MU
  11 MD
  11 SI
  12 MN
  12 UA
  13 HR
  13 NI
  13 UY
  14 HT
  14 HU
  14 NA
  14 NP
  14 RS
  15 BG
  15 GT
  15 SV
  16 ZW
  17 CM
  17 DZ
  17 MM
  17 VN
  17 ZM
  18 DK
  19 BF
  19 CI
  20 MG
  20 SE
  21 BE
  21 CR
  21 ET
  21 LA
  21 SN
  21 TG
  22 PK
  22 SG
  23 BA
  23 CZ
  23 IR
  23 NO
  24 BD
  25 FJ
  25 KR
  26 EC
  26 LK
  27 MW
  27 NZ
  29 GH
  32 TW
  35 PE
  36 AE
  36 AT
  37 MA
  40 MY
  41 CL
  43 CH
  44 KH
  45 KE
  47 SA
  47 UG
  49 TR
  49 VE
  50 NG
  53 RU
  70 CO
  72 CN
  81 TH
  82 RO
  90 AR
  91 NL
  93 GR
  94 PL
 100 JP
 109 TZ
 117 ZA
 134 CA
 137 ES
 140 PT
 152 MX
 162 AU
 171 GB
 190 FR
 217 IN
 269 BR
 272 DE
 446 US
 455 PH
 504 IT
1433 ID
7536 Rev
```

To join it to a country map, add a comma after the count and then do a table join in QGIS:

```
for IP in `cat inasafe.txt | awk '{print $2}' | sort | uniq`; do geoiplookup $IP; done |  awk '{print $4}' | sed 's/,//g' | sort | uniq -c | awk '{print $1 "," $2}' | sort -n > /tmp/inasafe.csv
```


I made a map from the result in QGIS by doing a join onto a country layer using ISO codes:

![Result created in QGIS](https://pbs.twimg.com/media/CYhKwtoWsAAFh1h.png:large)

I used the following expression for the download count to turn it from string to int and write nulls as zeros:

```
CASE
WHEN ("inasafe_field_1" is NULL) THEN 0
ELSE
 format_number(  "inasafe_field_1" ,0)
END
```

I used Jenks natural breaks to classify the layer. Here is the updated map for 19 March 2018:

