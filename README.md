# zimbra-piler-connector

Integracja **Single Sign-On (SSO)** pomiędzy systemem **Zimbra** i archiwum **Mailpiler**. 


## Obsługiwane funkcje

- **Logowanie jednym kliknięciem (SSO):** bezpośrednie logowanie z klienta webowego Zimbry do Mailpilera.
- **Obsługa aliasów:** automatyczny dostęp do wiadomości powiązanych zarówno z adresem głównym, jak i aliasami użytkownika.
- **Obsługa list dystrybucyjnych:** automatyczny dostęp do wiadomości wysłanych na listy dystrybucyjne, których członkiem jest użytkownik.
- **Bezpieczne uwierzytelnianie:** dane autoryzacyjne szyfrowane są kluczem asymetrycznym i przekazywane do serwera archiwum (**RSA-SHA256**).

## Status projektu

- [x] Single Sign-On (SSO) z Zimbry do Mailpilera
