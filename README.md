## Visão geral do projeto
Este projeto implementa uma API REST para gerenciamento de pessoas.
A API permite:

- listar pessoas
- criar pessoas
- visualizar uma pessoa específica
- atualizar dados
- deletar registros

A aplicação utiliza:
- Django para estrutura do backend
- Django REST Framework para criação da API
- SQLite como banco de dados padrão

## 1. Modelo de dados (**models.py**)
```bash
class Person(models.Model):
    name = models.CharField(max_length=100)
    email = models.EmailField(unique=True, blank=True)
    age = models.IntegerField()

    def __str__(self):
        return self.name
```

| Campo | Tipo         | Descrição      |
| ----- | ------------ | -------------- |
| name  | CharField    | Nome da pessoa |
| email | EmailField   | Email único    |
| age   | IntegerField | Idade          |

Quando executamos:
```bash
python manage.py makemigrations
python manage.py migrate
```

O **Django** cria a tabela:
```bash
app_person
```

no banco **SQLite**

Exemplo de registro no banco:

```bash
id | name     | email           | age
1  | Gustavo  | g@email.com     | 25
```

## 2. Serializer (**serializers.py**)
```bash
class PersonSerializer(serializers.ModelSerializer):
    class Meta:
        model = Person
        fields = ['name', 'email', 'age']
```
O serializer faz a conversão entre:
| Banco de dados | JSON            |
| -------------- | --------------- |
| objeto Python  | resposta da API |

Objeto Python:

```bash
Person(name="Ana", email="ana@gmail.com", age=30)
```

JSON retornado pela API:
```bash
{
  "name": "Ana",
  "email": "ana@email.com",
  "age": 30
}
```

## 3. View (**views.py**)
```bash
class PersonViewSet(viewsets.ModelViewSet):
    queryset = Person.objects.all()
    serializer_class = PersonSerializer
```

O ModelViewSet do **Django REST Framework** cria automaticamente as operações CRUD.

| Método HTTP | Operação               |
| ----------- | ---------------------- |
| GET         | listar                 |
| GET (id)    | detalhe                |
| POST        | criar                  |
| PUT         | atualizar              |
| PATCH       | atualizar parcialmente |
| DELETE      | deletar                |

Ordem de Execução:

Request HTTP → ViewSet → Serializer → Model → Database → Serializer → Response JSON

## 4. Rotas do app (**app/urls.py**)
```bash
router = routers.DefaultRouter()
router.register(r'persons', PersonViewSet)

urlpatterns = [
    path('', include(router.urls)),
    path('api-auth/', include('rest_framework.urls')),
]
```

O DefaultRouter do **Django REST Framework** cria automaticamente as rotas da API.

Rotas Geradas:
```bash
GET     /api/persons/
POST    /api/persons/
GET     /api/persons/{id}/
PUT     /api/persons/{id}/
PATCH   /api/persons/{id}/
DELETE  /api/persons/{id}/
```

## 5. Rotas principais (**config/urls.py**)
```bash
urlpatterns = [
    path('admin/', admin.site.urls),
    path('api/', include('app.urls')),
]
```
Isso conecta o app ao projeto.

Resultado final das rotas:

| URL             | Função                |
| --------------- | --------------------- |
| `/admin/`       | painel administrativo |
| `/api/`         | raiz da API           |
| `/api/persons/` | CRUD de pessoas       |

## 6. Configurações da API (**settings.py**)
```bash
REST_FRAMEWORK = {
    "DEFAULT_PERMISSION_CLASSES": [
        "rest_framework.permissions.DjangoModelPermissionsOrAnonReadOnly"
    ]
}
```

Isso significa:
- Usuários anônimos podem apenas ler
- Usuários autenticados podem modificar

## 7. Fluxo completo de uma requisição
Exemplo de acesso:
```bash
http://127.0.0.1:8000/api/persons/
```

Fluxo Interno
```bash
Browser
   ↓
config/urls.py
   ↓
app/urls.py
   ↓
Router
   ↓
PersonViewSet
   ↓
Queryset (Person.objects.all())
   ↓
Banco SQLite
   ↓
Serializer
   ↓
JSON Response
```

Resposta JSON exemplo:
```bash
[
  {
    "name": "Ana",
    "email": "ana@email.com",
    "age": 30
  },
  {
    "name": "Carlos",
    "email": "carlos@email.com",
    "age": 40
  }
]
```