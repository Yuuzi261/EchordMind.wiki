EchordMind’s architecture is modular and designed for scalability, separating concerns across multiple components. Below is a detailed breakdown of the project’s structure, module functionalities, and data flow.

### Project Structure

- **`bot.py`**: Main entry point, initializes the Discord bot and loads cogs.
- **`cogs/conversation.py`**: Handles conversation logic for direct messages.
- **`configs/`**: YAML files for configuration management.
- **`core/`**: Core utilities and classes (e.g., `Cog_Extension`).
- **`locales/`**: Language files for internationalization.
- **`src/`**: Source directory containing key modules:
  - **`config.py`**: Loads and manages configurations.
  - **`llm/`**: Language model services (`base.py`, `gemini_service.py`, `factory.py`).
  - **`memory_service.py`**: Manages short-term and long-term memory.
  - **`vector_store/`**: Vector storage implementations (`base.py`, `chroma.py`, `factory.py`).
  - **`utils/`**: Utility functions (e.g., `i18n.py`, `reporter_utils.py`).

### Key Components

#### 1. Bot Initialization (`bot.py`)
- **Purpose**: Sets up the Discord bot with intents for message handling and loads extensions (cogs).
- **Key Features**:
  - Loads environment variables (`DISCORD_TOKEN`, `USER_ID`).
  - Defines event handlers:
    - `on_ready`: Logs bot startup and loads cogs.
    - `on_error`: Logs unhandled errors.
  - Temporary DM functionality for testing.
- **Dependencies**: `discord.py`, `dotenv`, `src/setup_logger`.

#### 2. Conversation Cog (`cogs/conversation.py`)
- **Purpose**: Manages direct message interactions with users.
- **Key Features**:
  - Listens for `on_message` events, ignoring guild messages and bot messages.
  - Processes user input:
    - Retrieves long-term memories via `MemoryService`.
    - Fetches short-term history.
    - Generates responses using `LLMServiceInterface`.
    - Updates memory with new messages.
  - Handles errors with configurable exception messages.
- **Dependencies**: `discord.py`, `src/memory_service`, `src/llm`, `src/config`.

#### 3. Configuration (`src/config.py`)
- **Purpose**: Centralizes configuration loading from YAML files into an `AppConfig` object.
- **Key Features**:
  - Loads settings with defaults for:
    - Base settings (e.g., `model_default_temperature`).
    - Personality (e.g., `system_prompt`).
    - Exception messages (e.g., `no_response_exception`).
    - Role settings (e.g., `user_role`).
  - Provides fallback defaults if files are missing.
- **Dependencies**: `yaml`, `os`.

#### 4. LLM Service (`src/llm/`)
- **Structure**:
  - **`base.py`**: Defines `LLMServiceInterface` with abstract methods (`generate_response`, `summarize_conversation`, `get_embedding`).
  - **`gemini_service.py`**: Implements the interface for Gemini, handling response generation, summarization, and embeddings.
  - **`factory.py`**: Creates LLM service instances based on configuration.
- **Key Features**:
  - Generates responses with system prompts, history, and RAG context.
  - Supports optional timestamp and weather prompts.
  - Validates models and handles API errors.
- **Dependencies**: `google.genai`, `src/utils`.

#### 5. Memory Service (`src/memory_service.py`)
- **Purpose**: Manages conversation memory for context continuity.
- **Key Features**:
  - **Short-term Memory**: Uses a `deque` per user, capped at `max_history_length` (20 turns).
  - **Long-term Memory**: Stores summaries in a vector store, triggered at `summarization_threshold` (16 turns).
  - Retrieves relevant memories for RAG using embeddings.
  - Summarizes conversations when thresholds are met.
- **Dependencies**: `collections.deque`, `src/llm`, `src/vector_store`.

#### 6. Vector Store (`src/vector_store/`)
- **Structure**:
  - **`base.py`**: Defines `VectorStoreInterface` with methods for adding and searching memories.
  - **`chroma.py`**: Implements the interface using ChromaDB for persistent storage.
  - **`factory.py`**: Instantiates vector store backends.
- **Key Features**:
  - Stores memories with embeddings and user-specific metadata.
  - Searches memories using cosine similarity.
- **Dependencies**: `chromadb`.

#### 7. Utilities (`src/utils/`)
- **Submodules**:
  - **`core_utils/i18n.py`**: Internationalization support.
  - **`integrations/reporter_utils.py`**: Weather reporting (partially implemented).
- **Purpose**: Provides helper functions for various tasks.

### Data Flow

1. **Message Received**:
   - `conversation.py`’s `on_message` triggers for DMs.
2. **Memory Retrieval**:
   - `MemoryService` fetches relevant long-term memories and short-term history.
3. **Response Generation**:
   - `GeminiAssistant` generates a response using the system prompt, history, user input, and RAG context.
4. **Response Delivery**:
   - Response is split (if >2000 chars) and sent to the user.
5. **Memory Update**:
   - `MemoryService` adds the user input and bot response to short-term memory.
   - If the threshold is reached, it summarizes and stores the summary in the vector store.

This architecture ensures modularity, context retention, and extensibility, with clear separation between bot logic, memory management, and LLM interactions.