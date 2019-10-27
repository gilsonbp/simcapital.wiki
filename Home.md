# Documentação da API Sim Capital

## Sim Auth
Endpoins usados para o cadastro de novos usuários do sistema e autenticação
### Autenticação
- URL: `/token`
- Payload:
```
{
	"email": "teste@teste.com",
	"password": "minhasenha"
}
```
- Response:
> Retorna os tokens para as próximas requisições
```
{
  "refresh": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJ0b2tlbl90eXBlIjoicmVmcmVzaCIsImV4cCI6MTU3MjI5NDcxOSwianRpIjoiMDBlNTZjNzcxOWEwNDQwMWEwNjcyODZhNTI1M2E3ZjciLCJ1c2VyX2lkIjoiNjBkNzRlNzYtMzMwYS00MTdmLTg3ZjAtNGE0OTAyYzBhOGZmIn0.kXaCaPgW7YlKTEBuja-tV8yWincmIiONeCvUHBAekgA",
  "access": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJ0b2tlbl90eXBlIjoiYWNjZXNzIiwiZXhwIjoxNTc0ODAwMzE5LCJqdGkiOiI3MDQxMjkxMTRhZGI0YzE5ODhjN2RiNzY2MjcyYTBlNiIsInVzZXJfaWQiOiI2MGQ3NGU3Ni0zMzBhLTQxN2YtODdmMC00YTQ5MDJjMGE4ZmYifQ.aPDJfX55FBiUPP5J85DWp9xPYxTaSYUGLIZat8AAC6I"
}
```
### Criar Usuário
- URL: `/simauth/users/`
- Payload:
```
{
	"email": "teste6@teste.com",
	"password": "123456",
	"name": "Teste User",
	"is_superuser": true
}
```
- Response:
```
{
  "id": "90f17e3a-feed-47f3-8a34-869c7112c1b0",
  "email": "teste6@teste.com",
  "name": "Teste User",
  "is_superuser": true
}
```
### Editar Usuário
- URL: `/simauth/users/{id}/`
- Payload:
```
{
	"name": "User Teste 2",
	"is_superuser": false
}
```
- Response:
```
{
  "id": "90f17e3a-feed-47f3-8a34-869c7112c1b0",
  "email": "teste6@teste.com",
  "name": "User Teste 2",
  "is_superuser": false
}
```