# Versões configuradas

Extraídas dos manifests e lockfiles do checkout d3b9c319e107551534444f80d35011cae8f8b789. Não equivalem à versão instalada em um aparelho nem à versão efetiva do servidor em execução.

## mobile

Versão do pacote: 2.0.0.

| Dependência | Declarada | Resolvida no lock |
| --- | --- | --- |
| @react-native-async-storage/async-storage | 2.2.0 | 2.2.0 |
| @react-native-community/datetimepicker | 9.2.1 | 9.2.1 |
| @react-native-google-signin/google-signin | ^16.1.5 | 16.2.0 |
| expo | ^58.0.23 | 58.0.23 |
| expo-auth-session | ~58.0.17 | 58.0.17 |
| expo-build-properties | ~58.0.12 | 58.0.12 |
| expo-dev-client | ~58.0.20 | 58.0.20 |
| expo-document-picker | ~58.0.4 | 58.0.4 |
| expo-file-system | ~58.0.13 | 58.0.13 |
| expo-local-authentication | ~58.0.2 | 58.0.2 |
| expo-secure-store | ~58.0.2 | 58.0.2 |
| expo-splash-screen | ~58.0.13 | 58.0.13 |
| expo-status-bar | ~58.0.4 | 58.0.4 |
| expo-system-ui | ~58.0.7 | 58.0.7 |
| expo-web-browser | ~58.0.7 | 58.0.7 |
| react | ^19.3.0 | 19.3.0 |
| react-dom | ^19.3.0 | 19.3.0 |
| react-native | 0.88.1 | 0.88.1 |
| react-native-safe-area-context | ~5.11.1 | 5.11.1 |
| react-native-web | ^0.21.2 | 0.21.4 |
| @expo/ngrok | ^4.1.3 | 4.1.3 |

## backend

Versão do pacote: 1.0.0.

| Dependência | Declarada | Resolvida no lock |
| --- | --- | --- |
| bcryptjs | ^2.4.3 | 2.4.3 |
| cors | ^2.8.5 | 2.8.6 |
| dotenv | ^16.4.7 | 16.6.1 |
| express | ^4.21.2 | 4.22.3 |
| google-auth-library | ^11.3.0 | 11.3.0 |
| nodemailer | ^10.0.10 | 10.3.1 |
| pdfkit | ^0.20.2 | 0.20.2 |
| pg | ^8.13.1 | 8.23.0 |

## Aplicativo e infraestrutura

Versão Expo configurada: 2.0.0. Pacote Android: com.conradobr1.synple. Bundle iOS: com.conradobr1.synple. O Compose declara PostgreSQL 16; tags de imagem não fixam patch. O inicializador exige Node 22.13+. Os mínimos Android API 24/iOS 16.4 declarados em BuildProperties precisam ser conferidos na build gerada e não são garantia de compatibilidade de todos os módulos.
