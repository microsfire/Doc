# 🧠 Django ORM — QuerySet Cheatsheet

Guia rápido dos métodos mais usados para consultar, criar, atualizar e deletar dados no Django.

---

## 🔍 1. Consultas básicas

| Método | O que faz | Exemplo |
|--------|------------|---------|
| `all()` | Retorna todos os registros | `Card.objects.all()` |
| `filter(**condições)` | Filtra registros conforme parâmetros | `Card.objects.filter(client=cliente)` |
| `exclude(**condições)` | Exclui registros que atendem ao filtro | `Card.objects.exclude(status='fechado')` |
| `get(**condições)` | Retorna 1 registro ou erro se não existir | `Card.objects.get(id=1)` |
| `first()` / `last()` | Retorna o primeiro ou último registro | `Card.objects.filter(status='aberto').first()` |
| `exists()` | Retorna `True` se existir pelo menos um resultado | `Order.objects.filter(card=card).exists()` |
| `count()` | Retorna o número de registros encontrados | `Order.objects.filter(status='pendente').count()` |
| `order_by('campo')` | Ordena resultados (use `-campo` para desc) | `Client.objects.order_by('-name')` |
| `distinct()` | Remove duplicados | `Order.objects.values('client').distinct()` |

---

## 🧱 2. Criação e atualização

| Método | O que faz | Exemplo |
|--------|------------|---------|
| `create(**dados)` | Cria e salva um novo registro | `Card.objects.create(client=cliente)` |
| `get_or_create(**dados)` | Busca ou cria se não existir | `Card.objects.get_or_create(client=cliente)` |
| `update(**dados)` | Atualiza registros em massa | `Card.objects.filter(status='aberto').update(status='fechado')` |
| `save()` | Salva uma instância individual | `card.save()` |

---

## ❌ 3. Exclusão

| Método | O que faz | Exemplo |
|--------|------------|---------|
| `delete()` | Apaga um ou mais registros | `card.delete()` |
| *(em queryset)* | Apaga todos os resultados | `Card.objects.filter(status='fechado').delete()` |

---

## 🧮 4. Campos e valores específicos

| Método | O que faz | Exemplo |
|--------|------------|---------|
| `values('campo', 'outro')` | Retorna dicionários com os campos escolhidos | `Card.objects.values('id', 'client')` |
| `values_list('campo', flat=True)` | Retorna lista de valores simples | `Client.objects.values_list('id', flat=True)` |
| `only('campo')` | Carrega apenas certos campos (lazy) | `Card.objects.only('id', 'status')` |
| `defer('campo')` | Carrega tudo **menos** os campos indicados | `Card.objects.defer('description')` |

---

## 🔗 5. Relacionamentos (ForeignKey, ManyToMany, OneToOne)

| Método | O que faz | Exemplo |
|--------|------------|---------|
| `select_related('campo_fk')` | Faz *join* e otimiza consultas 1-N | `Order.objects.select_related('client')` |
| `prefetch_related('campo_m2m')` | Faz *prefetch* e otimiza N-N | `Client.objects.prefetch_related('cards')` |
| `related_name` | Nome para acessar o reverso da relação | `cliente.cards.all()` |
| `add()`, `remove()`, `clear()` | Manipula ManyToMany | `grupo.users.add(user)` |

---

## 🧠 6. Consultas avançadas

| Método / Função | O que faz | Exemplo |
|-----------------|------------|---------|
| `annotate()` | Adiciona campos calculados | `Client.objects.annotate(num_pedidos=Count('order'))` |
| `aggregate()` | Retorna somas / médias / contagens globais | `Order.objects.aggregate(total=Sum('value'))` |
| `Q()` | Cria filtros complexos (AND / OR) | `Card.objects.filter(Q(status='aberto') | Q(status='pendente'))` |
| `F()` | Refere-se a outro campo no mesmo modelo | `Order.objects.update(total=F('subtotal') + F('tax'))` |

---

## 🧰 7. Gerenciamento de QuerySets

| Método | O que faz | Exemplo |
|--------|------------|---------|
| `iterator()` | Itera sem carregar tudo na memória | `for c in Card.objects.iterator(): ...` |
| `exists()` | Verifica rapidamente se há resultados | `if not Order.objects.filter(client=c).exists(): ...` |
| `raw(sql)` | Executa SQL cru (use com cuidado) | `Card.objects.raw('SELECT * FROM app_card')` |

---

## 💬 8. Exemplos práticos no Django Shell

```python
from myapp.models import Card, Client, Order

# Buscar todos os cards
Card.objects.all()

# Filtrar cards de um cliente específico
Card.objects.filter(client__name='João')

# Contar quantos pedidos o cliente tem
Order.objects.filter(client__name='João').count()

# Criar um novo card
Card.objects.create(client=Client.objects.first())

# Ver pedidos relacionados a um card
c = Card.objects.first()
c.order_set.all()
```

---

## ⚡ Dica final

Use a documentação oficial do Django para ver **todos os métodos disponíveis e exemplos atualizados**:  
🔗 [Django ORM QuerySet API Reference](https://docs.djangoproject.com/en/stable/ref/models/querysets/)
