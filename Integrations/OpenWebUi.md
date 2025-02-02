## OpenWebUi Integration Guide

### Using Kokoro as the Model

You can use Kokoro as the model in OpenWebUI. Here's how you can integrate it:

1. **Set the Model**:
   - In OpenWebUI, go to the settings or configuration section.
   - Set the model to `kokoro`, api key to 'not-needed'

2. **Use Mapped OpenAI Voices**:
   - OpenWebUI supports mapped OpenAI voices. You can use any of the mapped voices directly.
   - To use a specific voice, set the `voice` parameter to the desired voice name.

3. **Use Direct Voice Names**:
   - If you prefer, you can use the direct voice names provided by Kokoro.
   - Set the `voice` parameter to the desired voice name.

4. **Running OpenWebUI as a Docker Container**:
   - If you are running OpenWebUI as a Docker container, and running FaskKoko as a docker container, you need to change the base URL to `host.docker.internal:8880/v1` in OpenWebUI
   - This ensures that OpenWebUI can communicate with the Kokoro FastAPI wrapper running in another Docker container.
