# SillyTavern Integration Guide

Once you have the API running, the base url will depend on whether you are running SillyTavern itself from Docker, or directly (if you used their installer, it's likely running directly). 

## Setup Instructions

1. Go to the `Extensions` menu in the top bar of SillyTavern. 

   <img src="https://github.com/user-attachments/assets/7ad6eb33-b538-4efc-b27b-797e1e755a6b" alt="Extensions menu" width="600" style="padding: 10px; border: 1px solid #ddd; border-radius: 5px;" />

2. Find the `TTS` menu on that page and where it asks you to `Select TTS Provider`, select `OpenAI Compatible`

   <img src="https://github.com/user-attachments/assets/5379bb56-4dd8-4d4e-b5fa-3479b6fae6f4" alt="TTS Provider selection" width="600" style="padding: 10px; border: 1px solid #ddd; border-radius: 5px;" />

3. Click the `Enabled` box, and if you want it running automatically, `Narrate user messages` and/or `Auto Generation`, etc. 

   <img src="https://github.com/user-attachments/assets/693d3305-2fce-49ad-b4e0-4dcc5c65832e" alt="Enable settings" width="600" style="padding: 10px; border: 1px solid #ddd; border-radius: 5px;" />

4. Fill in the provider endpoints:
   - If running directly: `http://localhost:8880/v1/audio/speech`
   - If running in Docker: `http://host.docker.internal:8880/v1/audio/speech`

5. You may have to hit the `Reload` button (the one right next to where it says OpenAI Compatible) to have it open up the remaining settings.

   <img src="https://github.com/user-attachments/assets/e2ba7f53-4533-4ef9-8fc4-7e2a7406b2a6" alt="Reload button" width="600" style="padding: 10px; border: 1px solid #ddd; border-radius: 5px;" />

6. Set the model as `kokoro`, the API Key as `not-needed`

7. In available voices: You can either use the known listed voices of the Kokoro model by name, or there is an auto-mapping of voices in the OpenAI (SillyTavern prefills these in as well). For auto-narration, you have to manually edit this line to map which character gets which voice:

   ```
   Remsky:alloy,Assistant:echo,fable,onyx,nova,shimmer
   ```

   <img src="https://github.com/user-attachments/assets/f680c277-c8b5-47b4-9833-32c212dc1ea2" alt="Voice mapping" width="600" style="padding: 10px; border: 1px solid #ddd; border-radius: 5px;" />

## Final Steps

Voila! You should now be able to go back to chat and select the option you want (e.g., "Narrate All Chat"), and it should start speaking.

<img src="https://github.com/user-attachments/assets/9203894b-3fde-44d8-8edf-e7a420105354" alt="Final settings" width="600" style="padding: 10px; border: 1px solid #ddd; border-radius: 5px;" />