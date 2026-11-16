# Plan: Puggbot

_Lars Finborud, INFO132, sem02, høst 2026_

## Problem

Det begynner å nærme seg eksamenstid, og flere av eksamenene jeg skal ta i år inneholder multiple choice-oppgaver. Jeg trenger en gøy måte å pugge til eksamen på, og helst uten å forlate terminalen, selvsagt!

## API

Jeg skal bruke [QuizAPI.io](https://quizapi.io/) sin API, som har en fin free tier og inneholder mange relevante programmerings- og IT-kategorier.

## Data

Her er quiz-json-objektet jeg får fra API'et, og som jeg skal bearbeide og representere i appen min:

```json
{
  "id": "quiz_abc123",
  "title": "JavaScript Fundamentals",
  "slug": "javascript-fundamentals",
  "description": "Test your knowledge of JS basics",
  "category": "Programming",
  "categoryId": "cat_javascript",
  "categoryName": "JavaScript",
  "categorySlug": "javascript",
  "topic": "Programming",
  "topicSlug": "programming",
  "difficulty": "MEDIUM",
  "tags": ["javascript", "web"],
  "questionCount": 10,
  "plays": 1250,
  "questions": [
    {
      "id": "q_1",
      "text": "What is the typeof null in JavaScript?",
      "type": "MULTIPLE_CHOICE",
      "difficulty": "MEDIUM",
      "explanation": "typeof null returns 'object' due to a legacy bug.",
      "order": 1,
      "answers": [
        { "id": "a_1", "text": "null", "isCorrect": false },
        { "id": "a_2", "text": "object", "isCorrect": true },
        { "id": "a_3", "text": "undefined", "isCorrect": false }
      ]
    }
  ]
}
```

For å representere disse data'ene i python vil jeg lage (data)klasser som representerer Quiz, Question og Answer. I definisjonene under framgår det hvilke datatyper som lagres i hvert felt. Jeg vil også bruke Enum som en datatype for å representere noen av multi-value verdiene, som Difficulty og QuestionType. Jeg fanger ikke opp alle feltene i json-objektet, fordi jeg ikke trenger ting som "slug" eller "order" for funksjonaliteten i min app.

```python
from dataclasses import dataclass
from enum import Enum

class Difficulty(Enum):
    EASY = "EASY"
    MEDIUM = "MEDIUM"
    HARD = "HARD"
    EXPERT = "EXPERT"

class QuestionType(Enum):
    MULTIPLE_CHOICE = "MULTIPLE_CHOICE"
    TRUE_FALSE = "TRUE_FALSE"
    OPEN_ENDED = "OPEN_ENDED"

@dataclass
class Quiz:
    id: str
    title: str  # max 200 chars
    categoryName: str
    difficulty: Difficulty
    tags: list[str]  # max 20 tags, max 50 chars each
    questionCount: int
    plays: int
    questions: list[Question]
    topic: str | None = ""
    description: str | None = ""  # max 2000 chars

@dataclass
class Question:
    id: str
    text: str
    type: QuestionType
    difficulty: Difficulty
    answers: list[Answer]
    explanation: str | None = ""

@dataclass
class Answer:
    id: str
    text: str
    isCorrect: bool

```

## Resultat

Brukeren skal kunne bruke dette programmet på kommandolinjen til å finne fram til relevante quizzer som er tilgjengelige gjennom QuizAPI, for eksempel ved å søke på `python` eller lignende søkeord, eller ved å bla gjennom kategorier. Deretter skal man kunne velge en enkelt quiz, og gjennomføre denne.

Når man gjennomfører en quiz blir man presentert for ett og ett spørsmål, med tilhørende nummererte svaralternativer. Man svarer ved å velge et nummer, og får deretter vite om man svarte riktig eller feil, og man får opp tilhørende forklaring, der dette er tilgjengelig. Etter at man har fullført en hel quiz får man en oversikt over hvor mange riktige svar man fikk.
