# Telegram Mini App Auth

Este proyecto proporciona herramientas para la autenticación de Telegram Mini Apps.

## Descripción

Este repositorio contiene módulos de Python para validar la autenticación de usuarios en Telegram Mini Apps utilizando:

- **auth_hash.py**: Autenticación usando verificación de hash
- **auth_hash_signature.py**: Autenticación usando verificación de hash y firma (signature)

## Instalación

```bash
pip install -r requirements.txt
```

## Uso

Los archivos `auth_hash.py` y `auth_hash_signature.py` están listos para implementar la lógica de autenticación.

### Autenticación con Hash

El archivo `auth_hash.py` contendrá la implementación de validación usando hash HMAC-SHA256.

### Autenticación con Hash y Signature

El archivo `auth_hash_signature.py` contendrá la implementación de validación usando hash y firma digital.

## Requisitos

- Python 3.8+
- Ver `requirements.txt` para las dependencias

## Licencia

MIT