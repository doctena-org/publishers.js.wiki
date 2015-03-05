## Introduction

The doxter Practice API is a service that returns information about doctor practices using HTTP requests. The service is accessed as an HTTP request and returns JSON only. The Pratice API uses a doxter ID to uniquely identify a practice.

### Authentication

The doxter Places uses BASIC AUTH to authenticate valid consumers. Contact Doxter to receive your credentials.


## Practice Search

A Practice Search returns a list of practices along with summary information about each practice.

A Nearby Search request is an HTTP URL of the following form:

```
GET https://www.doxter.de/api/practices/v1/search.json?parameters
```

**Optional parameters**

_(token explanation take verbatim from google calendar api)_

- `syncToken` - Token obtained from the nextSyncToken field returned on the last page of results from the previous request. It makes the result of this list request contain only entries that have changed since then. All events deleted since the previous list request will always be in the result set

- `pageToken` - Token specifying which result page to return. Optional.


## Search Responses

Search responses are returned JSON format. The following example shows a search result. The response has different fields depending on the type of practice.

```JSON
{
    "results": [
        {
            "id": "54dde78366323021eb550000",
            "type": "group",
            "formatted_name": "HNO Praxis Fuhrmann, Weikert, Hake",
            "name_components": {
                "company": "HNO Praxis Fuhrmann, Weikert, Hake"
            },
            "formatted_address": "Paracelsusstraße 1, 93053 Regensburg",
            "international_phone_number": null,
            "url": "http://www.doxter.de/practices/54dde78366323021eb550000",
            "rating": null,
            "job_titles": [
                "Hals-Nasen-Ohrenheilkunde"
            ],
            "focuses": [
                "Gleichgewichtsstörungen",
                "Schlechte Nasenatmung",
                "Verzögerte Sprachentwicklung"               
            ],
            "photos": [
                "https://doxter.s3.amazonaws.com/assets/images/doctors/54dde7b46632380011bb0000.jpeg"
            ],
            "insurances": [
                "GKV",
                "PKV"
            ],
            "geometry": {
                "location": {
                    "lat": 49.01040279999999,
                    "lng": 12.096912599999996
                }
            },
            "address_components": {
                "street": "Paracelsusstraße 1",
                "zip": "93053",
                "city": "Regensburg"
            },
            "status": "listed"
        },
        {
            "id": "54ddef6d3030312a5d420000",
            "type": "single",
            "formatted_name": "Dr. Marc Lamek",
            "name_components": {
                "gender": "Herr",
                "title": "Dr.",
                "first_name": "Marc",
                "last_name": "Lamek"
            },
            "formatted_address": "Rehmstr. 1a, 49080 Osnabrück",
            "international_phone_number": null,
            "url": "http://www.doxter.de/doctors/54ddef6d3030312a5d420000",
            "rating": 4.9,
            "job_titles": [
                "Implantologe",
                "Ästhetischer Zahnarzt",
                "Endodontologe",
                "Parodontologe"
            ],
            "focuses": [
                "Implantologie zertifiziert",
                "Endodontologie zertifiziert"
            ],
            "photos": [
                "https://doxter.s3.amazonaws.com/assets/images/doctors/54ddef6d3030312a5d420000.png"
            ],
            "insurances": [
                "GKV",
                "PKV"
            ],
            "geometry": {
                "location": {
                    "lat": 52.2694645,
                    "lng": 8.041485100000045
                }
            },
            "address_components": {
                "street": "Rehmstr. 1a",
                "zip": "49080",
                "city": "Osnabrück"
            },
            "status": "listed"
        },
        {
            "id": "54e30fb0666164000f910000",
            "type": "single",
            "formatted_name": "Dr. medic. stom. Roman Kogan & Kollegen",
            "name_components": {
                "gender": "Herr",
                "title": "Dr. medic. stom.",
                "first_name": "Roman",
                "last_name": "Kogan & Kollegen"
            },
            "formatted_address": "Schönhauser Allee 48, 10437 Berlin",
            "international_phone_number": null,
            "url": "http://localhost:3000/doctors/54e30fb0666164000f910000",
            "rating": null,
            "job_titles": [
                "Zahnarzt",
                "Ästhetischer Zahnarzt",
                "Endodontologe"
            ],
            "focuses": [
                "Vorsorge ist die beste Therapie",
                "Ästhetische Zahnheilkunde",
                "Endodontie (Wurzelkanalbehandlung)",
                "Parodontitisbehandlung",
                "Zahnersatz sowie Ästhetischer Zahnersatz",
                "Veneers (Verblendschalen)",
                "Bleaching"
            ],
            "photos": [
                "https://doxter.s3.amazonaws.com/assets/images/doctors/54e30fb0666164000f910000.jpeg"
            ],
            "insurances": [
                "GKV",
                "PKV"
            ],
            "geometry": {
                "location": {
                    "lat": 52.54212,
                    "lng": 13.41265999999996
                }
            },
            "address_components": {
                "street": "Schönhauser Allee 48",
                "zip": "10437",
                "city": "Berlin"
            },
            "status": "listed"
        },
        {
            "id": "54e31b2b61343711d24a0000",
            "type": "group",
            "formatted_name": "Zahnarztpraxis Dr. Tschackert & Kollegen",
            "name_components": {
                "company": "Zahnarztpraxis Dr. Tschackert & Kollegen"
            },
            "formatted_address": "Goethestraße 23, 60313 Frankfurt am Main",
            "international_phone_number": null,
            "url": "http://localhost:3000/practices/54e31b2b61343711d24a0000",
            "rating": null,
            "job_titles": [
                "Zahnmedizin",
                "Implantologie",
                "Ästhetische Zahnmediziner",
                "Endodontologie",
                "Parodontologie"
            ],
            "focuses": [
                "Ästhetische Zahnheilkunde (einziger Deutscher mit kompletter LVI-Ausbildung)",
                "Prophylaxe",
                "Paradontalerkrankungen",
                "Implantate (Branemark, Marktführer Weltweit)",
                "Gold-Inlay (Tucker-Technik)",
                "CMD",
                "Bleaching",
                "Endontologie",
                "Eigenes Labor",
                "Funktionsdiagnostik, Veneers, Angstpatienten",
                "Spezialisten für ästhetische Zahnheilkunde",
                "klassische Zahnheilkunde",
                "Endodontie",
                "Funktionsdiagnostik",
                "Veneers",
                "Angstpatienten"
            ],
            "photos": [
                "https://doxter.s3.amazonaws.com/assets/images/doctors/54e31b443530331b93030000.jpeg"
            ],
            "insurances": [
                "GKV",
                "PKV"
            ],
            "geometry": {
                "location": {
                    "lat": 50.114026,
                    "lng": 8.673966
                }
            },
            "address_components": {
                "street": "Goethestraße 23",
                "zip": "60313",
                "city": "Frankfurt am Main"
            },
            "status": "listed"
        },
        {
            "id": "54e32d736136380011130000",
            "type": "single",
            "formatted_name": "Hans-Peter Fenske",
            "name_components": {
                "gender": "Herr",
                "title": "",
                "first_name": "Hans-Peter",
                "last_name": "Fenske"
            },
            "formatted_address": "Kaiserin-Augusta-Allee 87, 10589 Berlin",
            "international_phone_number": null,
            "url": "http://localhost:3000/doctors/54e32d736136380011130000",
            "rating": null,
            "job_titles": [
                "Zahnarzt",
                "Ästhetischer Zahnarzt",
                "Parodontologe"
            ],
            "focuses": [],
            "photos": [
                "/assets/nophoto.jpg"
            ],
            "insurances": [
                "GKV",
                "PKV"
            ],
            "geometry": {
                "location": {
                    "lat": 52.52535,
                    "lng": 13.308499999999981
                }
            },
            "address_components": {
                "street": "Kaiserin-Augusta-Allee 87",
                "zip": "10589",
                "city": "Berlin"
            },
            "status": "listed"
        },
        {
            "id": "54e4644e3133621882490000",
            "type": "group",
            "formatted_name": "Praxis für Bewegungsmedizin Jan Granert",
            "name_components": {
                "company": "Praxis für Bewegungsmedizin Jan Granert"
            },
            "formatted_address": "Alter Amtshof 2-4, 04109 Leipzig",
            "international_phone_number": "+49 341 993 96908",
            "url": "http://localhost:3000/practices/54e4644e3133621882490000",
            "rating": null,
            "job_titles": [
                "Physikalische und Rehabilitative Medizin",
                "Sportmedizin"
            ],
            "focuses": [],
            "photos": [
                "/assets/nophoto.jpg"
            ],
            "insurances": [
                "GKV",
                "PKV"
            ],
            "geometry": {
                "location": {
                    "lat": 51.33742179999999,
                    "lng": 12.3696997
                }
            },
            "address_components": {
                "street": "Alter Amtshof 2-4",
                "zip": "04109",
                "city": "Leipzig"
            },
            "status": "deleted"
        },
        {
            "id": "54e46ce3613638168d650000",
            "type": "single",
            "formatted_name": "Ilse-Dorothea Pfundner",
            "name_components": {
                "gender": "Frau",
                "title": "",
                "first_name": "Ilse-Dorothea",
                "last_name": "Pfundner"
            },
            "formatted_address": "Zerrennerstr. 38, 75172 Pforzheim",
            "international_phone_number": null,
            "url": "http://localhost:3000/doctors/54e46ce3613638168d650000",
            "rating": null,
            "job_titles": [
                "Psychotherapie"
            ],
            "focuses": [],
            "photos": [
                "/assets/nophoto_female.jpg"
            ],
            "insurances": [
                "GKV",
                "PKV"
            ],
            "geometry": {
                "location": {
                    "lat": 48.8910033,
                    "lng": 8.694090200000005
                }
            },
            "address_components": {
                "street": "Zerrennerstr. 38",
                "zip": "75172",
                "city": "Pforzheim"
            },
            "status": "listed"
        },
        {
            "id": "54e478536566631746970000",
            "type": "single",
            "formatted_name": "Dr. Birgit Horschler-Fricke",
            "name_components": {
                "gender": "Frau",
                "title": "Dr.",
                "first_name": "Birgit",
                "last_name": "Horschler-Fricke"
            },
            "formatted_address": "Stübeheide 157, 22337 Hamburg",
            "international_phone_number": null,
            "url": "http://localhost:3000/doctors/54e478536566631746970000",
            "rating": null,
            "job_titles": [
                "Zahnärztin"
            ],
            "focuses": [],
            "photos": [
                "/assets/nophoto_female.jpg"
            ],
            "insurances": [
                "GKV",
                "PKV"
            ],
            "geometry": {
                "location": {
                    "lat": 53.6335214,
                    "lng": 10.054093500000022
                }
            },
            "address_components": {
                "street": "Stübeheide 157",
                "zip": "22337",
                "city": "Hamburg"
            },
            "status": "listed"
        },
        {
            "id": "54e6fe2e3262320817660000",
            "type": "group",
            "formatted_name": "Facharztzentrum Gorch Fock - Dr. Siegfried Bethge",
            "name_components": {
                "company": "Facharztzentrum Gorch Fock - Dr. Siegfried Bethge"
            },
            "formatted_address": "Gorch-Fock-Str. 15-19, 24848 Kropp",
            "international_phone_number": null,
            "url": "http://localhost:3000/practices/54e6fe2e3262320817660000",
            "rating": null,
            "job_titles": [
                "Allgemeinmedizin"
            ],
            "focuses": [],
            "photos": [
                "/assets/nophoto.jpg"
            ],
            "insurances": [
                "GKV",
                "PKV"
            ],
            "geometry": {
                "location": {
                    "lat": 54.4134093,
                    "lng": 9.495083000000022
                }
            },
            "address_components": {
                "street": "Gorch-Fock-Str. 15-19",
                "zip": "24848",
                "city": "Kropp"
            },
            "status": "listed"
        },
        {
            "id": "54e70950623030081ba70000",
            "type": "single",
            "formatted_name": "Zahngenial Dr. Hodawandkhani und Kollegen",
            "name_components": {
                "gender": "Herr",
                "title": "",
                "first_name": "Zahngenial Dr. Hodawandkhani",
                "last_name": "und Kollegen"
            },
            "formatted_address": "Goldgasse 2, 65183 Wiesbaden",
            "international_phone_number": null,
            "url": "http://localhost:3000/doctors/54e70950623030081ba70000",
            "rating": null,
            "job_titles": [
                "Zahnarzt",
                "Implantologe",
                "Ästhetischer Zahnarzt",
                "Parodontologe"
            ],
            "focuses": [
                "Parodontologie, Endodontie (Wurzelbehandlungen) und Prophylaxe gehören ebenso zu unserem Angebot wie Implantologie, Zahnimplantate inkl. 3D Planung und die ästhetische Zahnheilkunde, wie Bleaching oder Zahnersatz mit vollkeramischen Restaurationen (Cerec)."
            ],
            "photos": [
                "https://doxter.s3.amazonaws.com/assets/images/doctors/54e70950623030081ba70000.jpeg"
            ],
            "insurances": [
                "GKV",
                "PKV"
            ],
            "geometry": {
                "location": {
                    "lat": 50.08372540000001,
                    "lng": 8.241442600000028
                }
            },
            "address_components": {
                "street": "Goldgasse 2",
                "zip": "65183",
                "city": "Wiesbaden"
            },
            "status": "listed"
        },
        {
            "id": "54e710d664643527e6490000",
            "type": "single",
            "formatted_name": "Michael Rienäcker",
            "name_components": {
                "gender": "Herr",
                "title": "",
                "first_name": "Michael",
                "last_name": "Rienäcker"
            },
            "formatted_address": "Peterstr. 23, 26382 Wilhelmshaven",
            "international_phone_number": null,
            "url": "http://localhost:3000/doctors/54e710d664643527e6490000",
            "rating": null,
            "job_titles": [
                "Zahnarzt"
            ],
            "focuses": [
                "Computergestützte Zahnheilkunde",
                "Prophylaxe",
                "Digitales Röntgen",
                "Hypnose",
                "Naturheilkunde / Akupunktur / Homöopathie",
                "Behandlung von Angstpatienten"
            ],
            "photos": [
                "https://doxter.s3.amazonaws.com/assets/images/doctors/54e710d664643527e6490000.png"
            ],
            "insurances": [
                "GKV",
                "PKV"
            ],
            "geometry": {
                "location": {
                    "lat": 53.5218613,
                    "lng": 8.115736999999967
                }
            },
            "address_components": {
                "street": "Peterstr. 23",
                "zip": "26382",
                "city": "Wilhelmshaven"
            },
            "status": "listed"
        },
        {
            "id": "54e7181363653711cf540000",
            "type": "single",
            "formatted_name": "Dr. Ratheneow und Kollegen",
            "name_components": {
                "gender": "Herr",
                "title": "",
                "first_name": "Dr. Ratheneow",
                "last_name": "und Kollegen"
            },
            "formatted_address": "Louisenstraße 111, 61348 Homburg",
            "international_phone_number": null,
            "url": "http://localhost:3000/doctors/54e7181363653711cf540000",
            "rating": null,
            "job_titles": [
                "Kieferorthopäde"
            ],
            "focuses": [],
            "photos": [
                "/assets/nophoto.jpg"
            ],
            "insurances": [
                "GKV",
                "PKV"
            ],
            "geometry": {
                "location": {
                    "lat": 50.22443999999999,
                    "lng": 8.621610000000032
                }
            },
            "address_components": {
                "street": "Louisenstraße 111",
                "zip": "61348",
                "city": "Homburg"
            },
            "status": "listed"
        },
        {
            "id": "54e71f1e3965340011e90000",
            "type": "group",
            "formatted_name": "Gemeinschaftspraxis Dr. Schnaitmann, Dr. Schaffert, Dr. Trein",
            "name_components": {
                "company": "Gemeinschaftspraxis Dr. Schnaitmann, Dr. Schaffert, Dr. Trein"
            },
            "formatted_address": "Schwabstrasse 59, 70197 Stuttgart",
            "international_phone_number": null,
            "url": "http://localhost:3000/practices/54e71f1e3965340011e90000",
            "rating": null,
            "job_titles": [
                "Innere Medizin",
                "Hämatologie",
                "Allgemeinmedizin"
            ],
            "focuses": [],
            "photos": [
                "https://doxter.s3.amazonaws.com/assets/images/doctors/54e71f9066623123cb600000.jpeg"
            ],
            "insurances": [
                "GKV",
                "PKV"
            ],
            "geometry": {
                "location": {
                    "lat": 48.7718,
                    "lng": 9.157060000000001
                }
            },
            "address_components": {
                "street": "Schwabstrasse 59",
                "zip": "70197",
                "city": "Stuttgart"
            },
            "status": "listed"
        },
        {
            "id": "52f187fe067b97d1ae004977",
            "type": "group",
            "formatted_name": "Zahnarztpraxis Bessenroth",
            "name_components": {
                "company": "Zahnarztpraxis Bessenroth"
            },
            "formatted_address": "Ringstr. 37, 12205 Berlin",
            "international_phone_number": null,
            "url": "http://localhost:3000/practices/52f187fe067b97d1ae004977",
            "rating": null,
            "job_titles": [
                "Zahnmedizin",
                "Kinderzahnmedizin",
                "Implantologie",
                "Ästhetische Zahnmediziner",
                "Parodontologie",
                "Endodontologie"
            ],
            "focuses": [
                "Zahnerhaltung",
                "Zahnersatz (Prothetik)",
                "Alterszahnheilkunde",
                "Haus- und Heimbetreuung",
                "",
                "Ästhetische Zahnmedizin",
                "Kinderzahnheilkunde",
                "Implantologie",
                "Parodontologie",
                "Endodontologie"
            ],
            "photos": [
                "https://doxter.s3.amazonaws.com/assets/images/doctors/52f187fe067b97d1ae004978.jpeg"
            ],
            "insurances": [
                "GKV",
                "PKV"
            ],
            "geometry": {
                "location": {
                    "lat": 52.43654,
                    "lng": 13.291830000000004
                }
            },
            "address_components": {
                "street": "Ringstr. 37",
                "zip": "12205",
                "city": "Berlin"
            },
            "status": "deleted"
        },
        {
            "id": "54edfbf6393136000f2e0000",
            "type": "single",
            "formatted_name": "Dr. Joachim Hiller",
            "name_components": {
                "gender": "Herr",
                "title": "Dr.",
                "first_name": "Joachim",
                "last_name": "Hiller"
            },
            "formatted_address": "Kremmlerstraße 5, 70597 Stuttgart",
            "international_phone_number": null,
            "url": "http://localhost:3000/doctors/54edfbf6393136000f2e0000",
            "rating": null,
            "job_titles": [
                "Zahnarzt"
            ],
            "focuses": [],
            "photos": [
                "/assets/nophoto.jpg"
            ],
            "insurances": [
                "GKV",
                "PKV"
            ],
            "geometry": {
                "location": {
                    "lat": 48.74037000000001,
                    "lng": 9.151740000000018
                }
            },
            "address_components": {
                "street": "Kremmlerstraße 5",
                "zip": "70597",
                "city": "Stuttgart"
            },
            "status": "listed"
        },
        {
            "id": "51f371a420ccd373b8005f51",
            "type": "group",
            "formatted_name": "Praxis für Kieferorthopädie Dr. Dürr",
            "name_components": {
                "company": "Praxis für Kieferorthopädie Dr. Dürr"
            },
            "formatted_address": "Kufsteiner Str. 14, 83022 Rosenheim",
            "international_phone_number": null,
            "url": "http://localhost:3000/zahnarztpraxis-rosenheim/dr-duerr",
            "rating": 3,
            "job_titles": [
                "Kieferorthopädie"
            ],
            "focuses": [],
            "photos": [
                "/assets/nophoto_female.jpg"
            ],
            "insurances": [
                "GKV",
                "PKV"
            ],
            "geometry": {
                "location": {
                    "lat": 47.852778,
                    "lng": 12.126547100000039
                }
            },
            "address_components": {
                "street": "Kufsteiner Str. 14",
                "zip": "83022",
                "city": "Rosenheim"
            },
            "status": "deleted"
        },
        {
            "id": "51fa1c515406339acd003036",
            "type": "single",
            "formatted_name": "Dr. Hartmut H.-G. Völkner",
            "name_components": {
                "gender": "Herr",
                "title": "Dr.",
                "first_name": "Hartmut H.-G.",
                "last_name": "Völkner"
            },
            "formatted_address": "Töpferplatz 7, 45665 Recklinghausen",
            "international_phone_number": null,
            "url": "http://localhost:3000/zahnarzt-recklinghausen/dr-hartmut-h-dot-g-voelkner",
            "rating": null,
            "job_titles": [
                "Zahnarzt",
                "Oralchirurg",
                "Ästhetischer Zahnarzt"
            ],
            "focuses": [
                "Laserbehandlung | Schmerzfrei & Schnell",
                "Cerec",
                "Champions Implantate"
            ],
            "photos": [
                "https://doxter.s3.amazonaws.com/assets/images/doctors/51fa1c515406339acd003036.jpeg"
            ],
            "insurances": [
                "GKV",
                "PKV"
            ],
            "geometry": {
                "location": {
                    "lat": 51.6025369,
                    "lng": 7.272576000000072
                }
            },
            "address_components": {
                "street": "Töpferplatz 7",
                "zip": "45665",
                "city": "Recklinghausen"
            },
            "status": "listed"
        },
        {
            "id": "51b0ce6ccae8153e04007877",
            "type": "group",
            "formatted_name": "Praxis Jörg-Michael Kretschmar",
            "name_components": {
                "company": "Praxis Jörg-Michael Kretschmar"
            },
            "formatted_address": "Greifswalder Str. 122, 10409 Berlin",
            "international_phone_number": null,
            "url": "http://localhost:3000/practices/51b0ce6ccae8153e04007877",
            "rating": 5,
            "job_titles": [
                "Neurologie",
                "Psychiatrie",
                "Psychotherapie"
            ],
            "focuses": [],
            "photos": [
                "/assets/nophoto.jpg"
            ],
            "insurances": [
                "GKV",
                "PKV"
            ],
            "geometry": {
                "location": {
                    "lat": 52.5454,
                    "lng": 13.44760999999994
                }
            },
            "address_components": {
                "street": "Greifswalder Str. 122",
                "zip": "10409",
                "city": "Berlin"
            },
            "status": "listed"
        }
    ],
    "meta": {
        "nextSyncToken": "T1FNcjB4Nlc3OU1QczVBdFRqUGFmemxiSWU2alV6b2pnZ29ZQ2xSdElNdEJTNnBnWENNWHRiYStMZUJ0ZXpFTy0tcEhZVHd3eUwxeTBuQmpRcXdyUFA4dz09--c2e9930792560c97e6fd22c91a6ae3ba2100eb1a",
        "status": "OK"
    }
}
```





