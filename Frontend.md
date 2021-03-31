## Jak przygotować środowisko do uruchomienia aplikacji frontendowej:

1. Zainstalować [Node.js](https://nodejs.org/en/).
2. Usunąć pliki w folderze 
```
rm/del -r /src/main/javascript/com/*
```
2. W folderze src/main/javascript/com wykonać komendę:
```
npm create-react-app chatter
```
3. Usunąć pliki niedodane do repozytorium za pomocą:
```
git clean -f
```
4. Może być potrzebna komenda:
```
git restore .
```
5. Uruchomić aplikację komendą (w folderze src/main/javascript/com/chatter):
```
npm start
```

## Strona gówna:
 - [Home](Home)

