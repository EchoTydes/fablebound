# Yggdrasil

Yggdrasil is the Node.js (TypeScript) backend for FableBound. It provides REST and WebSocket APIs to manage, monitor, and control connected hardware, including the pneumatic and lighting subsystems.

## Setup & Usage

1. Install dependencies:
   ```bash
   npm install
   ```
2. Start the backend server:
   ```bash
   npm run start
   ```
   Or, start in development mode (with hot reload):
   ```bash
   npm run dev
   ```
3. Run automated tests:
   ```bash
   npm run test
   ```

## Project Structure
- `/src/api`   — HTTP/WebSocket entrypoints and handlers
- `/src/domain` — Core domain models & logic
- `/src/app`    — Application and service orchestration

## Contributing
We welcome pull requests! See the root `README.md` for contribution guidelines and important security notes.

## License

Licensed under the [MIT License](../LICENSE).
