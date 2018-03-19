# How to report on InaSAFE user stats

**Note:** this requires access to the logs on the QGIS plugins server.

## On QGIS.org server:

```
cd ~
mkdir logs
cd logs
sudo  cat /var/log/apache2/plugins.qgis.org/access.log | grep inasafe > inasafe.log
cat inasafe.log | grep "Mozilla\/5.0 QGIS" | awk '{ print $7 " " $1 }' | sort | grep -v static | grep -v search | grep download | grep -v most | grep -v tags | grep -v user | grep -v images | grep -v html > /tmp/inasafe.txt
```

This will create two files:

``~/logs/inasafe.log`` - all htaccess entries relating to InaSAFE
``/tmp/inasafe.txt`` - a filtered list from non-bots (actually only requests from QGIS plugin manager) and organised to be in the format:

```
/plugins/inasafe/version/3.2.4/download/ 85.XXX.XXX.XXX
/plugins/inasafe/version/3.2.4/download/ 85.XXX.XXX.XXX
/plugins/inasafe/version/3.2.4/download/ 85.XXX.XXX.XXX
```

The filtered list can be used to produce a countries list using geoip:

```
for IP in `cat /tmp/inasafe.txt | awk '{print $2}' | sort | uniq`; do geoiplookup $IP; done | sort | uniq
```

To produce a count of unique countries:

```
for IP in `cat /tmp/inasafe.txt | awk '{print $2}' | sort | uniq`; do geoiplookup $IP; done | sort | uniq | wc -l
```

To produce a count of unique IP addresses:

```
for IP in `cat /tmp/inasafe.txt | awk '{print $2}' | sort | uniq`; do geoiplookup $IP; done | sort | wc -l
```

To produce a count per country:

```
for IP in `cat /tmp/inasafe.txt | awk '{print $2}' | sort | uniq`; do geoiplookup $IP; done | sort | uniq -c | sed 's/GeoIP Country Edition: //g' | sort -n
```

Final report above will produce output like this:

```
      1 AD, Andorra
      1 AM, Armenia
      1 BS, Bahamas
      1 CF, Central African Republic
      1 CY, Cyprus
      1 DJ, Djibouti
      1 ER, Eritrea
      1 GA, Gabon
      1 GN, Guinea
      1 GY, Guyana
      1 IS, Iceland
      1 KG, Kyrgyzstan
      1 KM, Comoros
      1 LC, Saint Lucia
      1 MR, Mauritania
      1 OM, Oman
      1 TL, Timor-Leste
      1 TO, Tonga
      1 WS, Samoa
      2 BB, Barbados
      2 BY, Belarus
      2 DM, Dominica
      2 GE, Georgia
      2 GP, Guadeloupe
      2 HN, Honduras
      2 IP Address not found
      2 IQ, Iraq
      2 KW, Kuwait
      2 LB, Lebanon
      2 LT, Lithuania
      2 LV, Latvia
      2 ME, Montenegro
      2 PG, Papua New Guinea
      2 PS, Palestinian Territory
      2 RW, Rwanda
      2 SB, Solomon Islands
      2 SO, Somalia
      2 SS, South Sudan
      2 UZ, Uzbekistan
      2 VC, Saint Vincent and the Grenadines
      3 BN, Brunei Darussalam
      3 BT, Bhutan
      3 CU, Cuba
      3 JO, Jordan
      3 KZ, Kazakhstan
      3 ML, Mali
      3 MT, Malta
      3 PY, Paraguay
      3 RE, Reunion
      3 SD, Sudan
      4 BJ, Benin
      4 HK, Hong Kong
      4 LY, Libya
      4 MK, Macedonia
      4 MZ, Mozambique
      4 SY, Syrian Arab Republic
      4 SZ, Swaziland
      4 VU, Vanuatu
      5 AF, Afghanistan
      5 AL, Albania
      5 AZ, Azerbaijan
      5 FI, Finland
      6 CG, Congo
      6 CV, Cape Verde
      6 EG, Egypt
      6 IL, Israel
      6 NE, Niger
      7 JM, Jamaica
      7 SC, Seychelles
      7 SL, Sierra Leone
      8 A2, Satellite Provider
      8 DO, Dominican Republic
      8 IE, Ireland
      8 PR, Puerto Rico
      9 CD, Congo, The Democratic Republic of the
      9 CK, Cook Islands
      9 SK, Slovakia
      9 TN, Tunisia
      9 YE, Yemen
     10 BO, Bolivia
     10 EU, Europe
     10 LU, Luxembourg
     11 MU, Mauritius
     11 SI, Slovenia
     12 MD, Moldova, Republic of
     12 MN, Mongolia
     13 HR, Croatia
     13 NI, Nicaragua
     13 UA, Ukraine
     13 UY, Uruguay
     14 HT, Haiti
     14 HU, Hungary
     14 NA, Namibia
     14 NP, Nepal
     14 RS, Serbia
     15 BG, Bulgaria
     15 GT, Guatemala
     15 SV, El Salvador
     15 ZW, Zimbabwe
     17 CM, Cameroon
     17 DZ, Algeria
     17 MM, Myanmar
     18 BE, Belgium
     18 DK, Denmark
     18 ZM, Zambia
     19 BF, Burkina Faso
     19 CI, Cote D'Ivoire
     20 MG, Madagascar
     20 SE, Sweden
     21 CR, Costa Rica
     21 ET, Ethiopia
     21 LA, Lao People's Democratic Republic
     21 NO, Norway
     21 SN, Senegal
     21 TG, Togo
     22 CZ, Czech Republic
     22 PK, Pakistan
     23 BA, Bosnia and Herzegovina
     23 IR, Iran, Islamic Republic of
     23 SG, Singapore
     24 VN, Vietnam
     25 FJ, Fiji
     25 KR, Korea, Republic of
     26 BD, Bangladesh
     26 EC, Ecuador
     26 LK, Sri Lanka
     27 MW, Malawi
     27 NZ, New Zealand
     29 GH, Ghana
     32 TW, Taiwan
     35 PE, Peru
     36 AE, United Arab Emirates
     36 AT, Austria
     37 KH, Cambodia
     37 MA, Morocco
     40 MY, Malaysia
     41 CL, Chile
     43 CH, Switzerland
     44 KE, Kenya
     47 SA, Saudi Arabia
     47 UG, Uganda
     49 TR, Turkey
     49 VE, Venezuela
     50 NG, Nigeria
     52 RU, Russian Federation
     70 CO, Colombia
     72 CN, China
     81 TH, Thailand
     82 RO, Romania
     90 AR, Argentina
     91 NL, Netherlands
     94 GR, Greece
     94 PL, Poland
    100 JP, Japan
    109 TZ, Tanzania, United Republic of
    117 ZA, South Africa
    135 CA, Canada
    137 ES, Spain
    140 PT, Portugal
    152 MX, Mexico
    162 AU, Australia
    163 GB, United Kingdom
    194 FR, France
    217 IN, India
    269 BR, Brazil
    269 DE, Germany
    448 US, United States
    455 PH, Philippines
    503 IT, Italy
   1431 ID, Indonesia

```

To join it to a country map, add a comma after the count and then do a table join in QGIS:

```
for IP in `cat /tmp/inasafe.txt | awk '{print $2}' | sort | uniq`; do geoiplookup $IP; done | sort | uniq -c | sed 's/GeoIP Country Edition: /,/g' | sort -n > /tmp/inasafe.csv
```


I made a map from the result in QGIS by doing a join onto a country layer using ISO codes:

![Result created in QGIS](https://pbs.twimg.com/media/CYhKwtoWsAAFh1h.png:large)