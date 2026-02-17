# Objective: Practice designing prompts that mimic function calls.

    Create a prompt: “Simulate a weather API response for Paris today.”

    Define an expected JSON schema, e.g.:
    {
      "location": "Paris",
      "temperature_celsius": 18,
      "condition": "Cloudy"
    }

    Test the model with different cities and compare outputs.



“Pretend you are a weather machine. Give Paris weather in JSON.”
Show the exact shape: {"location": "", "temperature_celsius": number, "condition": ""}.
trying other cities, the shape stays the same — only the weather changes.