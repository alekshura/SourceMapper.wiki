[![NuGet](http://img.shields.io/nuget/v/Compentio.SourceMapper.svg)](https://www.nuget.org/packages/Compentio.SourceMapper)

**Roadmap**
| Status | Description |
| --- |---|
|[✔] |Basic interface and abstract class mapper
|[❌]|Collections mappings
|[❌]|Add Using property to `MapperAttribute` to use mappings from another mappers
|[❌]|Inverse mapping - `MappingAttribute` property that automaticly generates inverse mapping 
|[❔] |<del>Automatic casting</del> manual casing Attribute of the properties
|[✔] |Dependency injection containers automatic recognize container type and generating extensions methods for mappers
|[❌] |Dependency injection containers diagnostics
|[❔]|Linq extensions - generate extensions for mapping collections, e.g.: `IEnumerable<NoteDocumentDto> documentDtos = documentsDaos.MapToDto()`