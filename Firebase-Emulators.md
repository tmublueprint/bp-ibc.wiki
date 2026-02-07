## What are Firebase Emulators?
Emulators enable testing and local development with an environment that closely mirrors production behaviour without the risks (ex. accidentally deleting prod data), and costs associated with using the live Firebase services.

Emulators allow the bp-ibc application to interact with local instances of Firebase services such as Firestore (storage) and Auth. 

## Usage
To run/use the emulators simply run
`
docker compose up --build
`.
The emulator start command has already been included into the emulator dockerfile so no changes will be needed unless a new emulator is needed. Emulator jar files will be installed automatically when the command container is built.
After the emulator has successfully started, the addresses for each will be printed out.<br>
<img width="644" height="174" alt="image" src="https://github.com/user-attachments/assets/608e2174-7664-4c32-a5aa-924c63f6b454" />

Each address also includes a UI for visualizing data, and wizards for inserting data. See below.
### Overview UI
<img width="560" height="400" alt="image" src="https://github.com/user-attachments/assets/866e5de3-f983-4c79-a1fd-0aacc440ba34" />

### Auth UI
<img width="560" height="250" alt="image" src="https://github.com/user-attachments/assets/1cfa8167-654e-4f47-98fd-8e0e7bdcf3e4" /> <br>
<img width="560" height="875" alt="image" src="https://github.com/user-attachments/assets/a1e30d28-2713-4d6b-88c6-ff718d41852c" />


### Firestore UI
<img width="560" height="250" alt="image" src="https://github.com/user-attachments/assets/18b7793e-2000-4d60-a7fb-0875fae39e6f" /> <br>
<img width="560" height="560" alt="image" src="https://github.com/user-attachments/assets/bbbaecfc-14bf-495a-972d-2685a58c16eb" />


## Adding a new emulator 
If another emulator is needed, a list of files where key changes were made is shown below. See [PR#43](https://github.com/tmublueprint/bp-ibc/pull/43/) as an example, where the setup for the authentication emulator was done.

| File | File description | Addition(s) |
| ----------- | ----------- | ----------- |
| firebaseAdmin.ts | firebase app (backend) | <ol><li>Tell firebase to use an emulator service (set env variable) </li><li>Specify address for emulator </li></ol> |
| firebaseApp.ts | firebase app (frontend) |  <ol><li>Tell firebase to use an emulator service (func call)</li><li>Specify address for emulator </li></ol> | 
| firebase.json  | firebase CLI config | <ol><li>Add new emulator entry</li><li>Specify address, port for emulator</li></ol> |
| dockerfile.emulator | emulator docker file | <ol><li>Expose ports specified in firebase.json so app can interact with emulator</li><li>Include new emulator in start command</li></ol>|
| compose.yaml | docker compose config file | Include port for emulator specified by firebase.json | 
