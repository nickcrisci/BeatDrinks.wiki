# Einarbeitung Javascript und Node.js für das GdW-Projekt

## Generelles
Um den aktuellen Stand des Verständnis über Javascript und Node.js geordnet festhalten zu können, werden beide Themen hier separiert. Zwar geht Javascript mit Node.js einher bzw. nutzt die Node.js-Laufzeitumgebung Javascript. in den einzelnen Abschnitten werden sowohl Mitschriften, als auch Übungen aufgezeigt.

***

## Javascript
Wie bereits in den Vorlesungen erwähnt, aber auch von Teammitgliedern empfohlen wurde, habe ich das [Freecodecamp](https://www.freecodecamp.org/learn) zur Einübung der Logik von Javascript genutzt. Ausschlaggebend waren die Arbeitsblätter, welche nicht 1zu1 umgesetzt wurden, sondern mir als Anlaufstelle bereitstanden, um eigene Anwendungslogiken auszuprobieren.

### Mitgeschriebener Code aus der Node.js-Videoreihe
    'use strict' //zur unüblichen Auslösung eines Abbruchs bei Fehlern

    const http = require('http')
    const path = require('path')

    const express = require('express') //Referenzierung Funktion aus express

    const clientDirectory = path.join(__dirname, 'client') //Referenzierung index.html

    const app = express() //express() gibt RequestListener zurück, auf was die Konstante referenziert

    const logger = require('./logger')

    app.use(logger({  //middleware: wird vor dem eigentlichen get verarbeitet
        level: 'DebugLog'
    }))

    app.use('/', express.static(clientDirectory))

    app.get('/', (req, res) => { //handler wird nicht angesprochen, da root bereits die index.html zeigt
        const person = {
            firstName: 'Paul',
            lastName: 'Johne',
            rootpage: 'My Homepage'
        }
        
        //res.send('Hallo du Webapp!')
        res.send(person)
        //res.status(500).send('internal server error')
    })

    app.get('/blog/:year/:month/:day?', (req, res) => { //day? ist optional
        if (req.query.format === 'html') {
            res.send(`<h1>${req.params.day}.${req.params.month}.${req.params.year}</h1>`)
            return
        }
        
        res.send({
            year: req.params.year, // + 0 zum Konvertieren
            month: req.params.month,
            day: req.params.day || '01'
        })
    })

    const server = http.createServer(app) //app ist drop-in-replacement

    server.listen(3000, () => {
        console.log('Server is listening to port 3000.')
    })

***

(weiterer code)

***

## Node.js
Für das Verständnis von Node.js wurde primär die Videoreihen von [thenativeweb](https://www.thenativeweb.io/learning/techlounge-nodejs#playlist) verwendet und parallel mitgekodiert. Um im Projekt angemessen voranzukommen, sollen mindestens die ersten 10 Videos aus der Reihe angeschaut werden. Aus zeitlichen und technischen Schwierigkeiten konnten davon zum aktuellen Stand (10.12.2020) nur 5 von 10 Videos vollständig bearbeitet werden.

### Mitgeschriebener Code aus der Node.js-Videoreihe mit Kommentaren
 const hi = require("hi.json")
 const test = require("http")

***