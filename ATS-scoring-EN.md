# ATS scoring

The value "CV passt (%)" says how well your profile matches the requirements of a posting. It is built like the pre-screening in applicant tracking systems (ATS).

## The calculation

1. A list of requirements is derived from the posting. Each has a weight: must-have counts 2, nice-to-have counts 1.
2. Each requirement is checked against your profile:
   - fully met: 1 point
   - only related or only basics: 0.5 points
   - missing: 0 points
3. The value is the sum of weight times points divided by the sum of weights, in percent and rounded.
4. Willingness to travel is not counted. It is shown clearly in the posting so you know what you sign up for.

## Who creates the list

1. Claude reads the posting and writes the score with a reason ("fits: … missing: …").
2. The shortcut can let Apple Intelligence create the list. The script then calculates the value. The app shows "Apple-KI:" instead of "Claude:". Claude's ratings are never overwritten.
3. A program on the Mac can use a local model (Qwen3 via Ollama). This was an experiment to score without cloud costs. It was compared with Claude's values and is paused, because the local model rated the fit too high on average.

## Why the calculation is fixed

If you know the rules you can check the value and compare scorers. The calculation lives in the script (`parseSpec_`, `atsScore_`), and further implementations follow the same rules. The tests check an example.

## What the value is not

It does not predict an invitation. It helps decide where a tailored CV is worth it. In this project the threshold for a tailored CV was 70 percent.
