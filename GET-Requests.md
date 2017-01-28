###main URL###
http://www.intro.dvc-icta.nl/SpeurtochtApi/web

***/user***  informatie over alle users

    "id": 3,
    "name": "michael",
    "pin": 0

***/user/{id}***  informatie over een enkele user

    zie /user

***/speurtocht***  informatie over alle speurtochten

    "id": 1,
    "naam": "Speurtocht 112",
    "opleiding": "Ict",
    "informatie": "ict 1ste jaars speurtocht",
    "is_deleted": false

***/speurtocht/{id}***	informatie over een enkele speurtocht

    zie /speurtocht

***/marker***		informatie over alle markers

    "id": 1,
    "name": "Hoofdingang",
    "latitude": 51.7986,
    "longitude":  4.68061,
    "info": "hier bevind zich de hoofdingang van Da Vinci",
    "question_id": 2,
    "is_qr": false,
    "is_visible": true

***/marker/{id}***  informatie over een enkele speurtocht

    zie /marker

***/vraag***  informatie over alle vragen

    "id": 1,
    "vraag": "hoe heet deze mooie school?",
    "answer_1": "Da Vinci",
    "answer_2": "Albeda",
    "answer_3": "Zadkine",
    "answer_4": "In Holland",
    "correct_answer": "Da Vinci",
    "points": 100

***/vraag/{id}***  informatie over een enkele vraag

    zie /vraag

***/highscores***  informatie over alle highscores van ***alle*** users op ***alle*** questen

    "id": 1,
    "score": 2300,
    "user_id": 3,
    "quest_id": 1,
    "markers_completed": 0,
    "user": 
    [{
        "id": 3,
        "name": "michael",
        "pin": 0
    }]
    
***/highscores/{quest_id}***  informatie over alle highscores van ***alle*** users op een ***enkele*** quest

    zie /highscores

***/highscores/{quest_id}/{user_id}***  informatie over alle highscores van een ***enkele*** user op een 					***enkele*** quest

    zie /highscores

***/locationuser***  alle informatie over welke users, op welke quest, welke locaties bezocht 				hebben

    "id": 3,
    "location_id": 2,
    "user_id": 3,
    "quest_id": 1,
    "answered": false,
    "answered_correct": true,
    "user":
    [{
        "id": 3,
        "name": "michael",
        "pin": 0
    }],
    "location":
    [{
        "id": 2,
        "name": "volgende straat",
        "latitude": 51.7989,
        "longitude": 4.68355,
        "info": "Dit is de volgendestraat",
        "question_id":3,
        "is_qr": true,
        "is_visible": false}],
    "quest":
    [{
        "id": 1,
        "naam": "Speurtocht 112",
        "opleiding": "Ict",
        "informatie": "ict 1ste jaars speurtocht",
        "is_deleted": false
    }]

***/locationuser/{user_id}***  gefilterd op specifieke user
    
    zie /locationuser

***/locationuser/{user_id}/{quest_id}***  gefilterd op specifieke user en specifieke quest
   
    zie /locationuser

***/koppeltochtuser*** 	informatie over alle users welke tocht is gestart

    "id": 1,
    "tocht_id": 1,
    "user_id": 3,
    "started_bool": true,
    "finished_bool": false,
    "user": 
    [{
        "id": 3,
        "name": "michael",
        "pin": 0
    }],
    "quest": 
    [{
        "id": 1,
        "naam": "Speurtocht 112",
        "opleiding": "Ict",
        "informatie": "ict 1ste jaars speurtocht",
        "is_deleted": false
    }]

***/koppeltochtuser/actievetochten/{user_id}***  informatie over welke tochten een specifieke user is gestart

    "id": 1,
    "naam": "Speurtocht 112",
    "opleiding": "Ict",
    "informatie": "ict 1ste jaars speurtocht",
    "is_deleted": false
    
***/koppeltochtlocatie***  informatie over welke locatie bij welke quest hoort

    "id": 1,
    "tocht_id": 1,
    "locatie_id": 1

***/koppeltochtlocatie/{quest_id}***  informatie van alle locaties die bij {quest_id} horen

    "id": 1,
    "name": "Hoofdingang",
    "latitude": 51.7986,
    "longitude": 4.68061,
    "info": "hier bevind zich de hoofdingang van Da Vinci",
    "question_id": 2,
    "is_qr": false,
    "is_visible": true