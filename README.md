# Intelligent Companion

A Java-based local assistant project with a browser interface, speech features, local data storage, and optional face login. This is a coursework project; some features require local models and services to be installed separately.

## Requirements

- Windows 10 or 11 (the launcher is `run.bat`)
- JDK 17 or newer
- Apache Maven 3.9 or newer, available on your `PATH`
- [Ollama](https://ollama.com/) running locally

Confirm Java and Maven are available in PowerShell:

```powershell
java -version
mvn -version
```

## Set up Ollama

Pull the models used by the application:

```powershell
ollama pull qwen2.5:3b
ollama pull nomic-embed-text
```

Keep Ollama running while using features that depend on it.

## Run on Windows

1. Clone or download this repository and open its folder.
2. Ensure Java, Maven, and Ollama are installed and available.
3. Double-click `run.bat`.
4. Wait for Maven to compile and start the application.
5. Open [http://localhost:8080](http://localhost:8080) in your browser.
6. Create your own account using the first-time setup page.

You can also start it from PowerShell in the project folder:

```powershell
mvn compile exec:java "-Dexec.mainClass=com.assistant.IntelligentAssistant"
```

## First-time account and face enrollment

Create your own account through the setup page. To enroll face login, sign in and use **Menu → Update Face ID**, then follow the prompts to capture the requested angles. Enrollment data is created locally; do not upload personal face images or another user's data.

Face matching has not been verified against photo or video spoofing. Do not use it as the only security control.

## Models and local data

The `models` and `piper` folders contain resources used by speech and inference features. The large `models/emotion_model.onnx` file is excluded from this repository because it exceeds GitHub's per-file upload limit. Features that require that model may be unavailable until you obtain it separately and place it at that path. No download link is currently provided.

The application may create local database files, recordings, and face enrollment data. Those are user-specific and should remain out of version control. Each person should create their own account and enrollment on their own computer.

## Troubleshooting

- If `run.bat` cannot find Java or Maven, install JDK 17+ and Maven 3.9+, add them to `PATH`, then open a new terminal and try again.
- If Ollama-backed features cannot connect, start Ollama and confirm both models above are installed.
- If speech or inference features report missing resources, check that the `models` and `piper` folders are next to `run.bat` and `pom.xml`.
- If the browser does not open automatically, visit `http://localhost:8080` after startup.
