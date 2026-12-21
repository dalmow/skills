# Testes bons e ruins

Os exemplos são em TypeScript, mas a ideia vale para qualquer stack.

## Comportamento, não implementação

```typescript
// RUIM: quebra ao refatorar, mesmo sem mudar o comportamento
await checkout(cart, payment);
expect(paymentService.process).toHaveBeenCalledWith(cart.total);

// BOM: observa o resultado pela interface pública
const result = await checkout(cart, paymentMethod);
expect(result.status).toBe("confirmed");
```

## Verificar pela interface

```typescript
// RUIM: contorna a interface
await createUser({ name: "Alice" });
expect(await db.query("SELECT * FROM users WHERE name = 'Alice'")).toBeDefined();

// BOM
const user = await createUser({ name: "Alice" });
expect((await getUser(user.id)).name).toBe("Alice");
```

## Tautologia

```typescript
// RUIM: o esperado repete a implementação
expect(total(items)).toBe(items.reduce((s, i) => s + i.price, 0));

// BOM
expect(total([{ price: 10 }, { price: 5 }])).toBe(15);
```

## Outros anti-padrões

- **Mock de colaborador interno:** se o código é seu, use o real.
- **Mock que diverge:** retorna ou lança o que a dependência real nunca faria. Baseie-o em
  resposta gravada, documentação, tipos ou teste de contrato.
- **Fatiamento horizontal:** todos os testes primeiro e a implementação depois.

## Facilitar o teste

- Receba as dependências externas em vez de criá-las dentro da função.
- Prefira retornar um resultado a alterar estado.
- Na fronteira, uma função por operação (`getUser`, `createOrder`), não um `fetch` genérico.
