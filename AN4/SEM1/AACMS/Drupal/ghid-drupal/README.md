# EduPortal – Drupal 11 în HA cu Docker Compose

Ghid pas cu pas pentru subiectul de laborator **„EduPortal – Cursuri și Evenimente Academice”** (Administrarea aplicațiilor de tip CMS, UPT):

- Drupal 11 cu Docker Compose: 3 instanțe Drupal, MariaDB și nginx ca load balancer
- instalare cu profilul Standard, `settings.php` (`hash_salt`, `trusted_host_patterns`)
- limbă, nume și slogan, pagini, articole, taxonomie și meniu
- temă creată de la zero (`base theme: false`)
- probleme întâlnite și soluțiile lor

Ghidul complet e în **[ghid-drupal-eduportal.pdf](ghid-drupal-eduportal.pdf)**.

## Compilare

```bash
latexmk -xelatex ghid-drupal-eduportal.tex
```

Capturile de ecran sunt în `img/`.
