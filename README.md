# Liberty Rtcomm Healthcare Sample ✅

**WebSphere Liberty sample application demonstrating real-time communications (rtcomm) for a healthcare help desk.**

---

## Overview 🔧
This sample contains a small web application showcasing real-time communication flows (patient, agent, doctor) built for IBM WebSphere Liberty (rtcomm). It includes a WAR web application and a Liberty server configuration used to run the sample locally or deploy to Cloud Foundry (Bluemix).

- Parent project: `sample.rtcomm.healthcare`
- Web app: `rtcomm.healthcare.app` (WAR)
- Liberty server config: `rtcomm.healthcare.wlpcfg` (server zip assembled by the build)

---

## Key features ✨
- Patient / Agent / Doctor sample UI (Bootstrap + JS)
- Liberty integration demonstrating LTPA token retrieval (`HCareIdentity` servlet)
- Front-end build automated via Maven (`frontend-maven-plugin`) — installs Node/npm and runs Bower
- Maven replacer plugin populates `rtcommConfig.json` and Liberty `server.xml` with timestamped topic path and default Messagesight host

---

## Prerequisites 📋
- Java (compatible with the project; pom uses source/target 1.6 — use a suitable JDK)
- Apache Maven
- (Optional) Local WebSphere Liberty installation if you prefer not to use the one downloaded during build
- (Optional) Cloud Foundry CLI for Bluemix deploys

---

## Build & Run (Command Line) ▶️
1. Clone the repository:

```bash
git clone https://github.com/jfmartinez/sample.rtcomm.healthcare.git
cd sample.rtcomm.healthcare
```

2. Build with Maven (this will build the WAR, download Liberty, assemble server, and run frontend tasks):

```bash
mvn install
```

3. Run the server from the `rtcomm.healthcare.wlpcfg` directory:

```bash
cd rtcomm.healthcare.wlpcfg
mvn liberty:run-server
```

Access the sample at: http://localhost:9080/

If you used a local Liberty installation for the build, supply the install dir:

```bash
mvn install -Dwlp.install.dir=/path/to/wlp
mvn liberty:run-server -Dwlp.install.dir=/path/to/wlp
```

---

## Running in Eclipse (WDT) 🛠️
Follow the steps in `docs/eclipse-setup.md` to import the Maven projects and add the `rtcomm.healthcare.wlpcfg` user directory to a Liberty runtime. The `docs` directory contains detailed Eclipse/WDT setup notes.

---

## Deploy to Bluemix / Cloud Foundry ☁️
Package the server and push using `cf` CLI. Example:

```bash
cf push <appName> -p rtcomm.healthcare.wlpcfg/servers/RtcommHealthcareServer/RtcommHealthcareServer.zip
```

(See `docs/command-line-setup.md` for details.)

---

## Configuration 🔧
- `rtcomm.healthcare.app/src/main/webapp/rtcommConfig.json.template` is filtered at build time into `rtcommConfig.json` by Maven Replacer (see `pom.xml`).
- The replacer also generates `rtcomm.healthcare.wlpcfg/servers/RtcommHealthcareServer/server.xml` from its template.
- By default the Messagesight host is configured as `messagesight.demos.ibm.com` and the RTComm topic path is set to `/HCare-<timestamp>/` during build.

---

## Sample Accounts (for demo) 🧾
From `index.html`:
- Patients: `patient1@somecompany.com`, `patient2@somecompany.com` (password: `password`)
- Agents: `agent1@ibmhealth.com`, `agent2@ibmhealth.com` (password: `password`)
- Doctors: `doctor1@ibmhealth.com`, `doctor2@ibmhealth.com` (password: `password`)

---

## Project Structure 🔍
- `rtcomm.healthcare.app/` - web application resources and Java sources
  - `src/main/webapp/` - UI, templates, JS, CSS
  - `src/main/java/` - servlets (eg. `HCareIdentity.java` which demonstrates LTPA token retrieval)
- `rtcomm.healthcare.wlpcfg/` - Liberty server config and server assembly
- `docs/` - setup and run instructions for CLI and Eclipse

---

## Contributing & Debugging 💡
- Front-end dependencies are handled via the `frontend-maven-plugin` during the Maven build. You can run `mvn -pl rtcomm.healthcare.app install` to focus on the webapp build.
- If you need to modify rtcomm host/topic settings, edit the template files in `src/main/webapp` and `rtcomm.healthcare.wlpcfg/servers/` and rebuild.

---

## License
This sample is provided under the Apache License, Version 2.0 (see `LICENSE`).

---

## References
- `docs/command-line-setup.md` and `docs/eclipse-setup.md` for more detailed setup steps.
- Project POMs for build configuration and plugin details.

---

Happy testing! ⚡
