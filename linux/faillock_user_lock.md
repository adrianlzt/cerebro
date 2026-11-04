# faillock: bloqueo de usuarios por intentos fallidos

`pam_faillock` (PAM) cuenta los intentos de login fallidos de cada usuario y, si se supera un umbral, bloquea la cuenta durante un tiempo (o hasta que se desbloquee a mano). Mientras está bloqueada, ni siquiera la contraseña correcta funciona (login, ssh con contraseña, sudo, su…).

Configuración en `/etc/security/faillock.conf`:

```
deny = 3              # nº de fallos antes de bloquear
fail_interval = 900   # ventana (s) en la que se cuentan los fallos
unlock_time = 600     # segundos de bloqueo (0 = hasta desbloqueo manual)
even_deny_root        # aplicar también a root (por defecto no)
dir = /var/run/faillock  # dónde se guardan los registros (uno por usuario)
```

Los registros están en `/var/run/faillock/<usuario>` (tmpfs, se borran al reiniciar).

## Comprobar

```bash
# Fallos de un usuario
faillock --user adrian

# Todos los usuarios con registros
faillock
```

Ejemplo de salida:

```
adrian:
When                Type  Source                                           Valid
2026-11-04 10:12:31 RHOST 192.168.1.50                                         V
2026-11-04 10:12:40 RHOST 192.168.1.50                                         V
2026-11-04 10:12:52 TTY   pts/1                                                V
```

Si hay `deny` o más líneas con `V` (válidas, dentro de `fail_interval`), el usuario está bloqueado.

En los logs aparece algo como:

```bash
journalctl -t sudo -t login -t sshd | grep -i faillock
# pam_faillock(sshd:auth): Consecutive login failures for user adrian account temporarily locked
```

## Limpiar (desbloquear)

```bash
# Desbloquear un usuario
sudo faillock --user adrian --reset

# Desbloquear todos
sudo faillock --reset
```

Si no se tiene sudo (te has bloqueado a ti mismo), esperar `unlock_time` o entrar como root (por defecto root no se bloquea).

En sistemas antiguos (RHEL 7 y anteriores) se usaba `pam_tally2`: `pam_tally2 --user adrian` / `pam_tally2 --user adrian --reset`.
