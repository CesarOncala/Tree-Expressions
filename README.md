# Tree-Expressions

Experimentos de estudo com **Expression Trees** (`System.Linq.Expressions`) em C#: como montar código em tempo de execução, compilar para um delegate e executá-lo.

> 🇺🇸 English version below.

## O que tem aqui

O `Program.cs` está dividido em `#region`s. Cada uma é um experimento independente, e basta descomentar a que você quer rodar:

1. **Simple Expression Tree:** monta `(x, y) => x == y` para dois objetos `Animal` e compila para `Func<Animal, Animal, bool>`.
2. **Expression Tree Invoke Method:** gera uma lambda que chama um método estático (`Expression.Call`) com parâmetros criados dinamicamente.
3. **Reflection Get Dynamic SetMethod:** pega o `set` de uma propriedade com reflection e cria um `Action<Animal, object>` que converte o valor (`Expression.Convert`) e chama o setter. Assim dá para atribuir propriedades pelo nome, sem o custo de `PropertyInfo.SetValue`.

Essa última técnica virou a base da biblioteca [Reflection](https://github.com/CesarOncala/Reflection).

## Como rodar

```powershell
dotnet new console -n TreeExpressions
# substitua o Program.cs gerado pelo deste repositório e descomente uma região
dotnet run --project TreeExpressions
```

---

## 🇺🇸 English

Study experiments with C# **Expression Trees**: building code at runtime, compiling it into delegates and running it. Each `#region` in `Program.cs` is a standalone experiment: an equality lambda, a dynamic static-method call, and a compiled property setter built from reflection metadata. The last one became the base of my [Reflection](https://github.com/CesarOncala/Reflection) helper. Uncomment one region and `dotnet run`.
