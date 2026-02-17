# Objective: Create prompts that produce structured machine-readable output.

    Write a prompt that asks for unstructured information (e.g., “List three cities with their populations.”).

    Rewrite the prompt to enforce structured JSON output:

        Example: “Return the following in JSON format: [{city: string, population: number}].”

    Test with multiple inputs and verify the JSON stays valid.

Firstly, UNSTRUCTURED INFORMATION: “List three cities with their populations.” 
STRUCTURED INFORMATION: “Return JSON like [{city: string, population: number}].”
Then test again and again to make sure the boxes (JSON) stay perfect and not broken.