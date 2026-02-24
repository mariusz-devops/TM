# Laboratorium: Testowanie Mobilne (Headless & Static Analysis)
**Prowadzący:** Mariusz Dworniczak  
**Student:** [Twoje Imię i Nazwisko]

---

## 🏗️ Architektura Kursu
Kurs skupia się na profesjonalnej analizie i automatyzacji aplikacji mobilnych przy użyciu podejścia **Cloud-Ready / Headless**. Eliminujemy problemy sprzętowe (emulatory), skupiając się na narzędziach CLI, analizie statycznej, Appium Server oraz bezpieczeństwie.

---

## 📅 BLOK 1: Przygotowanie Środowiska (Tooling)
Pobranie obrazów Dockerowych stanowiących bazę narzędziową dla całego semestru.

### 1.1 Pobieranie obrazów
```bash
docker pull appium/appium:latest
docker pull bitnami/android-sdk:latest
docker pull opensecurity/mobsf:latest