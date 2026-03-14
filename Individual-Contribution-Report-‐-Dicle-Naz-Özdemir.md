**Member:** Dicle Naz Özdemir 
---

## 1. Responsibilities
My key responsibilities until the first milestone was to guide the team for the workflow (almost like a scrum master role) and bring the mobile app project to a state that includes some core features such as defining the API modules and types, setting up authentication, chat messaging, general home feed and navigation structure in the app. 
- **Navigation and app shell:** Defining and implementing the app’s navigation structure (bottom tabs, stacks), folder structure, and integration with authentication (AuthProvider, RootNavigator).
- **API layer:** Adding API modules and types (auth, chats, services, users, comments, audit logs, etc.) and ensuring consistent use across screens.
- **Feature implementation:** Delivering end-to-end features for the milestone: home screen with service listing and filtering, chat/messaging (including handshake and WebSocket flows), and profile screen with achievements.
- **UI/UX and quality:** Implementing screens and reusable components, fixing issues from code review (navigation, logout, styling), and improving loading and error handling.
- **Configuration and tooling:** App and EAS configuration (e.g. `app.json`, `eas.json`), build/deploy setup, and test configuration (e.g. Jest, API tests).

---

## 2. Main Contributions

- **Project bootstrap and navigation setup, TypeScript configurations: folder structure, BottomTabNavigator, API client and modules (auth, chats, forum, handshakes, notifications, publicChat, reputation, services, comments, tags, transactions, users, admin, wikidata, types). Later: AuthProvider, RootNavigator, AuthStack, token storage, logout, HomeScreen with service listing and filtering, ServiceCard, QuickFilters, Login/Register/Menu/Messages/Profile screens, and dependency/error-handling refinements.

- **Home screen and app configuration (branch `home-screen` → PR #3):** 
 Refactored app config and navigation; integrated Limelight SDK; extended API (comments, audit logs, websocket URLs); added ServiceDetailScreen, ImagePreviewModal, PostServiceTabButton; improved HomeScreen, ServiceCard, ChatScreen, MessagesScreen; added GroupChatScreen and PublicChatScreen; Jest and API test suite; then addressed PR feedback (navigation logic, UI tweaks) and fixed the logout button.

- **Chat and messaging (branch `chat-messages` → PR #4):** 
 Chat API interfaces and `chatMessages` module; refactored ChatScreen and MessagesScreen to use them; loading states and error handling for chat.

- **Profile screen (branch `profile-screen` → PR #5):** 
 Profile screen layout and styling; display of user info; achievements constants and AchievementsSection component; later “chat completion” work on the profile-screen branch.

- **Chat handshake and WebSocket UX (branch `chat-handshake` → PR #6):** 
 `getGroupChat` API, service types (e.g. "Event", participant count); `useChatWebSocket` and `useHandshake` hooks; ChatInputBar, ChatMessageBubble, ChatHandshakeBanner, ChatTopMeta; refactored ChatScreen to use these hooks and components; chat types and utils; ServiceDetailScreen updates.

---

## 3. Code-Related Significant Issues

- **Navigation and auth flow:** Resolved navigation and UI issues raised in PR review (commit `dd224d1`): ProfileStack simplification, ServiceCard adjustments, LoginScreen/RegisterScreen/ProfileScreen refinements, and color constants.
- **Logout behavior:** Fixed logout button (commit `c75c290`) so it correctly clears session and redirects.
- **Chat loading and errors:** Improved error handling and loading states in MessagesScreen and chat flows (commits `8008151`, `825f584`), including dependency cleanup (e.g. removing unused async-storage) and clearer error handling in the API client.
- **Config and build:** Fixed tsconfig base config extension (commit `4363f35`); added EAS build profiles and safe area handling for the tab bar (commit `d92a725`).
- **Testing:** Added and maintained API tests (Jest) for multiple modules (auth, admin, chats, client, forum, handshakes, notifications, publicChat, reputation, services, servicesComments, tags, transactions, users, wikidata) and test helpers/mocks, supporting regression safety for the demo.
- **Documentation:** Authored `deployment.md` (EAS build profiles, versioning, store submission, troubleshooting), enabling repeatable builds and submission for the milestone.

**Relevant PRs and commits:**

| Issue / area              | PR(s)                   | Relevant commits                |
| ------------------------- | ----------------------- | ------------------------------- |
| Navigation + review fixes | PR #3                   | `dd224d1`, `c75c290`            |
| Chat API and UX           | PR #4, #6               | `825f584`, `6c41cf9`            |
| Dependencies and errors   | (navigation-setup / #2) | `8008151`, `d757f80`, `7910607` |
| EAS and tab bar           | PR #7                   | `d92a725`                       |

---

## 4. Non-Code-Related Significant Issues

- **Deployment and release process:** Documented how to build and deploy the app (EAS profiles, versioning, store submission, secrets) in `deployment.md`, reducing ambiguity for the team and for the demo.
- **PR and integration workflow:** Merged several feature branches (PRs #3, #4, #5, #7) into the main line, keeping the integration path clear for the milestone demo.
- **Review feedback:** Addressed non-trivial PR review comments (navigation logic and UI enhancements) in commit `dd224d1`, improving maintainability and consistency without changing feature scope.
