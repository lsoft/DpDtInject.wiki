Welcome to the DpdtInject wiki!

# Назначение

Dpdt - это DI контейнер, основанный на использовании C# Source Generators. Dpdt старается выполнить всё, что возможно во время компиляции, чтобы процесс резолвинга зависимостей в рантайме происходил как можно быстрее.


# Статус

Это технологическое демо. Не бета, и даже не альфа.


# Дизайн

## Отладка ваших модулей

Из-за того, что source generators пишут новый код, который и будет исполняться, код, написанный Вами исполняться в рантайме не будет. Это недостаток дизайна с которым мы не планируем бороться.

Проблема не является сильно значимой для самих биндингов, но conditional предикаты этих биндингов необходимо уметь дебажить. Чтобы этого добиться, мы рекомендуем вызывать метод другого класса:

<span class="”notranslate”">
рекомендуем вызывать метод другого класса
</span>


<ul>
<li>Bird</li>
<li>Magic</li>
</ul>

<DIV CLASS="foooo">

*Markdown*

</DIV>

```csharp
    public partial class MyModule : DpdtModule
    {
        public override void Load()
        {
            Bind<IA, IA2>()
                .To<A>()
                .WithSingletonScope()
                .When(cc =>
                {
                    //here debugger is NOT working

                    return Debugger.Debug(cc);
                })
                ;
        }
    }

    public static class Debugger
    {
        public static bool Debug(IResolutionContext rc)
        {
            //here debugger is working
            return true;
        }
    }
```



## Синтакс

Примеры синтаксиса приведены в тестовом проекта, пожалуйста обратитесь к нему за дополнительной информацией.

## Выбор конструктора

Конструктор для биндинга выбирается во время компиляции, на основе двух принципов:

1. Constructors are filtered by `ConstructorArgument` filter. If no `ConstructorArgument` has defined, all existing constructors will be taken.
2. The constructor with the minimum number of parameters is selected to make binding.

Также, Dpdt вызовет ошибку компиляции, если биндинг содержит выражение `ConstructorArgument` с параметром, которого нет ни у одного конструктора данного типа.

## Scope

Bind clause with no defined scope raises a question: an author did forgot set a scope or wanted a default scope? We make a decision not to have a default scope and force a user to define a binding.

### Singleton

The only one instance of defined type is created. If instance is IDisposable then Dispose method will be invoked at the moment the kernel are disposing.

### Transient

Each resolution call results with new instance. Dispose for targets will not be invoked.

### Constant

(in progress)
Constant scope is a scope when the kernel receive an outside-created object. Its Dispose will not be invoked, because the kernel was not a parent of the constant object.