# Location Akinator
A web app that guesses the location a user is thinking of, including cities, countries, US states, or landmarks. The app uses a Cloudflare Worker powered by an OpenAI API key to ask questions and make educated guesses.

## Features
- Interactive yes/no/I don’t know questioning to narrow down locations.
- Provides confidence percentage when making a guess.
- Uses AI to dynamically generate relevant questions.
- Simple, responsive web interface.

## Usage
1. Open the app in your browser.
2. Answer the questions using the **Yes**, **No**, or **I don't know** buttons.
3. Continue until the AI makes a guess about your location.
4. The app displays the guessed location along with a confidence percentage.

## Technology Stack
- HTML, CSS, JavaScript (frontend)
- Cloudflare Worker (serverless backend)
- OpenAI API (for AI-driven questioning and location guessing)

## Example
**Question Flow:**
Q: Is it a country? → User: No
Q: Is it in Europe? → User: Yes
...
Guess: Paris, France (Confidence: 87%)


## How It Works
- The frontend displays questions and sends user answers to the Cloudflare Worker.
- The Worker communicates with OpenAI to generate the next question or make a guess.
- The AI strictly responds in JSON to ensure structured interaction.
- The app maintains conversation history to guide the questioning sequence.
