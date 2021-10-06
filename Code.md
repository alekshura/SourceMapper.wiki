# Code generation
The build time code generation based on `C# 9.0` code generators approach by marking `MainSourceGenerator` class that responsible for mapping generation
with `GeneratorAttribute` and impelmenting `ISourceGenerator` interface:

```csharp

[Generator]
public class MainSourceGenerator : ISourceGenerator
{
   public void Execute(GeneratorExecutionContext context)
   {
       if (context.SyntaxReceiver is null)
       {
            throw new ArgumentNullException(nameof(context), $"{nameof(context.SyntaxReceiver)} could not be null");
       }

       if (context.SyntaxReceiver is not MappersSyntaxReceiver receiver)
           return;

       var sourcesMetadata = SourcesMetadata.Create(GetDependencyInjectionType(context.Compilation.ReferencedAssemblyNames));

       foreach (var typeDeclaration in receiver.Candidates)
       {
           var model = context.Compilation.GetSemanticModel(typeDeclaration.SyntaxTree, true);
           var mapperType = model.GetDeclaredSymbol(typeDeclaration) as ITypeSymbol;

           if (mapperType is null || !IsMapperType(mapperType))
               continue;

             sourcesMetadata.AddOrUpdate(new MapperMetadata(mapperType));
       }

        var sourceGenerator = new CodeSourceGenerator(sourcesMetadata);
        sourceGenerator.GenerateMappings(context);
        sourceGenerator.GenerateDependencyInjectionExtensions(context);
     }
}

```
In the `Execute` method we check for our defined `MappersSyntaxReceiver`, which responsible for syntax changes only in interfaces and abstract classes
marked with `MapperAttribute`.

The next step in the method is Mappers `Metadata` initialization.

# Mappers metadata 
All objects that store information about mappings here called `metadata`. It is a facade to Roslyn API that shares only used information about 
mapped classes:

1. `IMetadata` - base interface for all metadata types 
2. `ISourcesMetadata` - stores all defined mappers in your assembly
3. `IMapperMetadata` - encapsulates all data for abstract class or interface that defines mappings
4. `IMethodMetadata` - encapsulates mappping method from mapper
5. `IPropertyMetadata` - encapsulates a property that is mapped
6. `ITypeMetadata` - encapsulates information about types that are mapped

# Processors
Processors are responsible for the code generation. The approaches for mappers based on interfaces and abstract classes are different that's why here used strategy pattern:

```csharp
internal class ProcessorStrategyFactory
{
    private readonly static Dictionary<TypeKind, IProcessorStrategy> _mappersStrategies = new()
    {
        { TypeKind.Interface, new InterfaceProcessorStrategy()},
        { TypeKind.Class, new ClassProcessorStrategy() }
    };

    internal static IProcessorStrategy GetStrategy(IMapperMetadata mapperMetadata)
    {
        if (!_mappersStrategies.ContainsKey(mapperMetadata.TypeKind))
        {
            return new InterfaceProcessorStrategy();
        }

        return _mappersStrategies[mapperMetadata.TypeKind];
    }
}
```  
Each processor strategy implements ```IProcessorStrategy``` interface and overrides ```AbstractProcessorStrategy```, 
e.g. for `InterfaceProcessorStrategy`:

```csharp
protected override string GenerateMapperCode(IMapperMetadata mapperMetadata)
{
    var result = @$"// <mapper-source-generated />
                    // <generated-at '{System.DateTime.UtcNow}' />

    using System;
    {(string.IsNullOrWhiteSpace(mapperMetadata?.Namespace) ? null : $"namespace {mapperMetadata?.Namespace}")}
    {{
       public class {mapperMetadata?.TargetClassName} : {mapperMetadata?.Name}
       {{
           public static {mapperMetadata?.TargetClassName} Create() => new();
                  
             { GenerateMethods(mapperMetadata) }                  
        }}
     }}
     ";

     return result;
}
```
 

The same approach is used for Dependency Injection processors that are depend on DI used in target assembly.


# Diagnostics

