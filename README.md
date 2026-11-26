Intelligent Assistant

=====================



A Java-based personal assistant project with a browser interface, speech features, local data storage, and optional face login.


Install Maven 3.9 or newer and add it to your PATH before launching run.bat


REQUIREMENTS

\------------

\- Windows 10 or 11, 64-bit

\- Java JDK 17 or newer

\- Ollama installed and running locally



Check that Java is available by opening PowerShell and running:



&#x20;   java -version



SET UP OLLAMA

\-------------

Open PowerShell and download the models used by the application:



&#x20;   ollama pull qwen2.5:3b

&#x20;   ollama pull nomic-embed-text



Make sure Ollama is running before launching the assistant.



LAUNCH THE APPLICATION

\----------------------

1\. Extract the project folder to a location you can access.

2\. Open the JavaApp folder.

3\. Double-click run.bat.

4\. Wait for Maven to compile and start the application.

5\. Open http://localhost:8080 in your browser.

6\. Complete the first-time account setup.



The project includes Maven. If the bundled Maven folder is missing, install Maven 3.9 or newer and add it to your PATH.



FIRST-TIME ENROLLMENT

\---------------------

Create your own account through the setup page. Configure your own email settings if you use email features. Do not use another person's account details.



To enroll face login after creating an account:

1\. Sign in with your email and password.

2\. Open Menu > Update Face ID.

3\. Capture the three requested face angles.



Face data is created locally when you enroll. The repository does not need personal face photos or an existing user database.



INCLUDED RESOURCES

\------------------

The models and piper folders provide local speech and inference resources used by some features. Keep them alongside run.bat and pom.xml. The application may have reduced functionality if required resources are missing.



LOCAL DATA AND PRIVACY

\----------------------

The application stores its database and any enrolled face data locally. Keep personal databases, credentials, recordings, and face enrollment data out of GitHub. Each user should create their own account and enrollment on their own computer.



Face matching has not been verified against photo or video spoofing, so do not rely on it as the only security control.



TROUBLESHOOTING

\---------------

\- If run.bat cannot find Java, install JDK 17 or newer and reopen the terminal.

\- If AI features cannot connect, confirm Ollama is running and both models above are installed.

\- If speech or inference features report missing resources, confirm the models and piper folders remain beside run.bat.

\- If the browser page does not open automatically, visit http://localhost:8080 after the application starts.




