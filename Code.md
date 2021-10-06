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


