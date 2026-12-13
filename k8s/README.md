# Nasazení do Kubernetes

1. Vytvoř soubor s hesly a vyplň v něm prázdné hodnoty:

   ```powershell
   Copy-Item k8s/secret.env.example k8s/secret.env
   ```

2. Nasaď:

   ```powershell
   kubectl apply -k k8s
   ```

3. Počkej, až aplikace naběhne:

   ```powershell
   kubectl -n viktorbures rollout status deployment/dotaznik
   ```

4. Zpřístupni ji na http://localhost:8000:

   ```powershell
   kubectl -n viktorbures port-forward service/dotaznik 8000:80
   ```

Poznámky:

- Když něco nenaběhne: `kubectl -n viktorbures logs deployment/dotaznik -c prestart`
- Novou verzi image načteš: `kubectl -n viktorbures rollout restart deployment/dotaznik`
- Heslo databáze a admina se použije jen při prvním vytvoření. Pozdější změna v `secret.env` je v databázi nezmění.
- Veřejná adresa: https://viktorbures.kube.sspu-opava.cz (viz `ingress.yaml`). Databáze se nezálohuje.
