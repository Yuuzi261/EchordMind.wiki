### Prerequisites

- **Python**: Version 3.8 or higher
- **Discord Account**: A bot token from the Discord Developer Portal
- **Gemini API Key**: Access to Google’s Gemini language model API
- **Dependencies**: Listed in `requirements.txt`

### Installation Steps

1. **Clone the Repository**
   ```bash
   git clone https://github.com/Yuuzi261/EchordMind.git
   cd EchordMind
   ```

2. **Set Up a Virtual Environment** 
   ```bash
   # venv
   python -m venv EchordMind
   source EchordMind/bin/activate  # On Windows: EchordMind\Scripts\activate
   ```

   ```bash
   # conda
   conda create -n EchordMind python=3.12
   conda activate EchordMind
   ```

3. **Install Dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Configure Environment Variables**
   Create a `.env` file in the root directory:
   ```env
   USER_ID=your_discord_user_id  # temporary, for testing
   LOG_LEVEL=INFO                # set DEBUG for more information
   LANG=en-us                    # now support en-us, zh-tw
   VECTOR_DB_PATH=data/
   DISCORD_BOT_TOKEN=your_discord_bot_token_here
   GEMINI_API_KEY=your_gemini_api_key_here
   GROK_API_KEY=your_grok_api_key_here
   ```

5. **Configure YAML Files**
   Copy the sample configuration files and customize them:
   ```bash
   cp configs/base_setting_sample.yaml configs/base_setting.yaml
   cp configs/exception_message_sample.yaml configs/exception_message.yaml
   cp configs/personality_sample.yaml configs/personality.yaml
   cp configs/role_settings_sample.yaml configs/role_settings.yaml
   ```
   Edit these files to adjust language, prompts, and error messages as needed.

6. **Run the Bot**
   ```bash
   python bot.py
   ```

### Configuration Details

- **`base_setting.yaml`**: General settings (e.g., `model_default_temperature`, `enable_timestamp_prompt`).
- **`exception_message.yaml`**: Custom error messages for various scenarios.
- **`personality.yaml`**: Defines the bot’s personality via `system_prompt` and summarization settings.
- **`role_settings.yaml`**: Specifies roles (e.g., `user`, `model`) for conversation tracking.