```
gpg --export-secret-keys > sec.asc_EXPORT
gpg --import sec.asc_EXPORT
gpg --edit-key {{ user@email }} trust quit
```