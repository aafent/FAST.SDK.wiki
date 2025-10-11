
[`< Back`](./)
---
# Namespace FAST.Core



## Objects

Name space **FAST.Core** contains the following objects: 

| Object name                | Signature                | Description              |
|:---------------------------|:-------------------------|:-------------------------|
| [anonymousHelper ](./fast.core.anonymoushelper) | `public static class anonymousHelper ` | Anonymous type helper  Methods for creating anonymous type dynamically.  | 
| [baseSerializer ](./fast.core.baseserializer) | `public class baseSerializer ` | Base serializer class to handle XML and JSON serialization and deserialization  | 
| [claimHelper ](./fast.core.claimhelper) | `public static class claimHelper ` | Claim Helper Class  | 
| [commandLineArguments ](./fast.core.commandlinearguments) | `public class commandLineArguments ` | Parse command line arguments into key/value pairs.  | 
| [commandLineExecutor ](./fast.core.commandlineexecutor) | `public class commandLineExecutor ` | Executes command line programs and batch files  | 
| [defaultFASTGlobals ](./fast.core.defaultfastglobals) | `` | Build-in FASTGlobals class with virtual methods.  | 
| [defaultFASTGlobalsAbstract ](./fast.core.defaultfastglobalsabstract) | `` | The abstract version of the defaultFASTGlobals class  | 
| [defaultFASTGlobalsVer2Abstract ](./fast.core.defaultfastglobalsver2abstract) | `` | The abstract version of the defaultFASTGlobals (Ver2) class  | 
| [dynamicInvocation ](./fast.core.dynamicinvocation) | `public abstract class dynamicInvocation ` | Dynamic Invocation Helper Class  | 
| [dynamicInvokation ](./fast.core.dynamicinvokation) | `` | #### Caution  Use dynamicInvocation class instead  ---  | 
| [emptyObject ](./fast.core.emptyobject) | `public class emptyObject : IemptyObject ` | An empty object to represent null or empty values in a type-safe way.  | 
| [enumHelper ](./fast.core.enumhelper) | `public class enumHelper ` | The enumeration helper (Enumerable, Enum)  | 
| [errorParser ](./fast.core.errorparser) | `public class errorParser ` | Error parser and helper for errors and exceptions  | 
| [ExpandoJSONConverter ](./fast.core.expandojsonconverter) | `public class ExpandoJSONConverter ` |  | 
| [fastBaseException ](./fast.core.fastbaseexception) | `` | fastBaseException is the base exception class for the FAST libraries.  All library exceptions are derived from this.  | 
| [fastComponent ](./fast.core.fastcomponent) | `public enum fastComponent ` | Enumeration of the FAST Components  | 
| [fastDisposable ](./fast.core.fastdisposable) | `` | Utility class that simplifies the usage of [IDisposable](https://docs.microsoft.com/en-us/dotnet/api/system.idisposable)  | 
| [fastExtensionAttribute ](./fast.core.fastextensionattribute) | `` |  | 
| [fastFiles ](./fast.core.fastfiles) | `public enum fastFiles ` | FAST Files  | 
| [fastFileVersions ](./fast.core.fastfileversions) | `public enum fastFileVersions ` | FAST File Versions  | 
| [fastInformation ](./fast.core.fastinformation) | `public static class fastInformation ` | Provides information about the current FAST.Core version  | 
| [FastKeyValuePair&lt;TKey, TValue&gt; ](./fast.core.fastkeyvaluepair-2) | `` | Based on | 
| [fastKeyValuePair_Extensions ](./fast.core.fastkeyvaluepair_extensions) | `public static class fastKeyValuePair_Extensions ` | Extension methods for [FastKeyValuePair&lt;TKey, TValue&gt;](./fast.core.fastkeyvaluepair-2)  | 
| [fastLocations ](./fast.core.fastlocations) | `public enum fastLocations ` | FAST File Locations  | 
| [baseFileSystemContexManager ](./fast.core.filesystem.basefilesystemcontexmanager) | `` | #### Caution  Use baseFileSystemContextManager instead  ---  | 
| [baseFileSystemContextManager ](./fast.core.filesystem.basefilesystemcontextmanager) | `public abstract class baseFileSystemContextManager ` | Base class to manage file system contexts, providing methods to interact with different file system entities.  | 
| [fsCommandStatus ](./fast.core.filesystem.fscommandstatus) | `public enum fsCommandStatus ` | Status codes for file system commands.  | 
| [IfileManagmentAdapter ](./fast.core.filesystem.ifilemanagmentadapter) | `` | Interface for file management operations such as browsing, creating, renaming, deleting, and copying files and folders.  | 
| [IfileSystemEntityModel ](./fast.core.filesystem.ifilesystementitymodel) | `public interface IfileSystemEntityModel ` |  | 
| [IfileSystemManager ](./fast.core.filesystem.ifilesystemmanager) | `public interface IfileSystemManager ` | Interface for managing file system operations.  | 
| [IlibraryItem ](./fast.core.filesystem.ilibraryitem) | `public interface IlibraryItem ` | Interface for classes that are supporting library items  | 
| [libraryItem ](./fast.core.filesystem.libraryitem) | `public class libraryItem : IlibraryItem ` | Library items main class  | 
| [genericsHelper ](./fast.core.genericshelper) | `public static class genericsHelper ` | A collection of helper methods for generics  | 
| [IcopyTo&lt;T&gt; ](./fast.core.icopyto-1) | `` | Interface for classes that are Cloneable and supporting copy method  | 
| [IcurrentDatetimeRetriever ](./fast.core.icurrentdatetimeretriever) | `public interface IcurrentDatetimeRetriever ` | Interface to declare that a class containing the current date and time fields.  | 
| [IdataCacheElement ](./fast.core.idatacacheelement) | `public interface IdataCacheElement ` | Interface for classing that supporting copy of the internal cache element to a destination class  | 
| [IdefaultConfiguration ](./fast.core.idefaultconfiguration) | `public interface IdefaultConfiguration ` | Interface indicates that a class supports default configuration management properties  | 
| [IemptyObject ](./fast.core.iemptyobject) | `public interface IemptyObject ` | An empty object to represent null or empty values in a type-safe way.  | 
| [Iexample ](./fast.core.iexample) | `public interface Iexample ` | Indicates that a class supports example serialization or example data output  | 
| [IFastGlobals ](./fast.core.ifastglobals) | `public interface IFastGlobals ` | Interface for a FASTGlobals class. Indicates that the class is the FASTGlobals class  | 
| [IFastGlobalsSupport ](./fast.core.ifastglobalssupport) | `` | Interface for classes that exposing FASTServices for biding by another classes  | 
| [IFastGlobalsUsingOnlySupport ](./fast.core.ifastglobalsusingonlysupport) | `public interface IFastGlobalsUsingOnlySupport ` | Interface for classes that supporting biding of FASTGlobal from another class that supporting them  | 
| [IFastGlobalsVer2 ](./fast.core.ifastglobalsver2) | `` | Interface to the Version2 of the FASTGlobals class implementation  | 
| [ImergeFrom&lt;T&gt; ](./fast.core.imergefrom-1) | `` | #### Caution  Do not used it. Implement code to do the same  ---  | 
| [IModelContainer&lt;modelType&gt; ](./fast.core.imodelcontainer-1) | `` | Interface that declares a model property of a class.  | 
| [InamedVariablesContainer ](./fast.core.inamedvariablescontainer) | `` | Elementary interface for variables containers.  The container can report the variable names in the container  | 
| [inetHelper ](./fast.core.inethelper) | `public static class inetHelper ` | Helper for internet,TCP,UTP methods, there are different versions for .NET and .NETCORE  | 
| [IniceToInstantiateOnConstructor ](./fast.core.inicetoinstantiateonconstructor) | `public interface IniceToInstantiateOnConstructor ` | Interface that indicates that a FAST Response Class can insatiate on the response constructor.  | 
| [IFastGlobalsHomeFolder ](./fast.core.interfaces.ifastglobalshomefolder) | `public interface IFastGlobalsHomeFolder ` | Interface to declare the FASTGlobals Home Folder filed  | 
| [IResultStatus ](./fast.core.iresultstatus) | `public interface IResultStatus ` | interface indicates the support a result status  | 
| [IvariablesContainer ](./fast.core.ivariablescontainer) | `public interface IvariablesContainer ` | Elementary interface for variables containers  Variable names are unknown to the container  | 
| [javaScriptSerializer ](./fast.core.javascriptserializer) | `` |  | 
| [json ](./fast.core.json) | `public class json ` | Wrapper to the JSON Serializer, using the FAST internal setup  As it is ancient code, use the .NET Json serializer  Original code (signatures) was the .NET Framework 1.0 SP1 back to December 2002  | 
| [jsonSerializer ](./fast.core.jsonserializer) | `public class jsonSerializer ` | Wrapper to the JSON Serializer, using the FAST internal setup and compatibility As it is ancient code, use the .NET Json serializer  Original code (signatures) was the .NET Framework 1.0 SP1 back to December 2002  | 
| [keyValuePairCollection&lt;KType, VType&gt; ](./fast.core.keyvaluepaircollection-2) | `` | A collection of key-value pairs with fast access by key.  Is also an IvariablesContainer for easy integration with other FAST components.  | 
| [listTypes ](./fast.core.listtypes) | `public enum listTypes ` | Defines the type of list: include or exclude.  | 
| [loc ](./fast.core.loc) | `public class loc ` | Localization helper class  | 
| [elementaryErrorContainer ](./fast.core.models.elementaryerrorcontainer) | `` |  | 
| [elementaryMultiErrorContainer ](./fast.core.models.elementarymultierrorcontainer) | `` |  | 
| [errorItem ](./fast.core.models.erroritem) | `` |  | 
| [errorsContainer&lt;T&gt; ](./fast.core.models.errorscontainer-1) | `` |  | 
| [errorsContainer ](./fast.core.models.errorscontainer) | `` |  | 
| [errorTypes ](./fast.core.models.errortypes) | `public enum errorTypes ` |  | 
| [IcommonInRowData ](./fast.core.models.icommoninrowdata) | `public interface IcommonInRowData ` |  | 
| [IconsumerNormalization ](./fast.core.models.iconsumernormalization) | `public interface IconsumerNormalization ` | implements a consumer normalization method  | 
| [IdataFoundQuestion ](./fast.core.models.idatafoundquestion) | `public interface IdataFoundQuestion ` |  | 
| [IerrorCarrier ](./fast.core.models.ierrorcarrier) | `` |  | 
| [IerrorExtractor ](./fast.core.models.ierrorextractor) | `public interface IerrorExtractor ` |  | 
| [IErrorItem ](./fast.core.models.ierroritem) | `public interface IErrorItem ` |  | 
| [IerrorQuestion ](./fast.core.models.ierrorquestion) | `public interface IerrorQuestion ` | Interface to implement the property hasError  | 
| [ImultiErrorCarrier ](./fast.core.models.imultierrorcarrier) | `` |  | 
| [IproducerNormalization ](./fast.core.models.iproducernormalization) | `public interface IproducerNormalization ` | Implement a producer normalization method  | 
| [IRow&lt;T&gt; ](./fast.core.models.irow-1) | `` |  | 
| [Irowset&lt;T&gt; ](./fast.core.models.irowset-1) | `` |  | 
| [IserviceResponse ](./fast.core.models.iserviceresponse) | `` |  | 
| [rowResponse&lt;T&gt; ](./fast.core.models.rowresponse-1) | `` |  | 
| [rowsResponse&lt;T&gt; ](./fast.core.models.rowsresponse-1) | `` |  | 
| [serviceResponse ](./fast.core.models.serviceresponse) | `` |  | 
| [objectCache ](./fast.core.objectcache) | `public class objectCache ` | Object Cache helper class  | 
| [reflectionHelper ](./fast.core.reflectionhelper) | `public class reflectionHelper ` | Reflection Helper  | 
| [resultStatus ](./fast.core.resultstatus) | `` | A class for the result status of a response  | 
| [serializer&lt;T&gt; ](./fast.core.serializer-1) | `` |  | 
| [setFromObjectsPolicy ](./fast.core.setfromobjectspolicy) | `public class setFromObjectsPolicy ` | Defines the policy for setting values from objects.  | 
| [streamHelper ](./fast.core.streamhelper) | `public static class streamHelper ` | Utility to help reading bytes and strings of a [Stream](https://docs.microsoft.com/en-us/dotnet/api/system.io.stream)  | 
| [string_Extensions ](./fast.core.string_extensions) | `public static class string_Extensions ` |  | 
| [stringCollectionResponse ](./fast.core.stringcollectionresponse) | `` | A Service Response containing a List of strings field with name: data  | 
| [stringResponse ](./fast.core.stringresponse) | `` | A Service Response containing a result a string value  | 
| [synonymsAttribute ](./fast.core.synonymsattribute) | `` | Attribute to define synonyms for a property or field in a class.  | 
| [toDoAttribute ](./fast.core.todoattribute) | `` | Attribute to mark code that needs to be done  | 
| [typeHelper ](./fast.core.typehelper) | `public static class typeHelper ` | Helper class for type operations  | 
| [variablesContainer ](./fast.core.variablescontainer) | `` | A container for named variables. This class implements IvariablesContainer and InamedVariablesContainer  It is one of the most used classes in FAST  | 
| [variablesContainer_Extensions ](./fast.core.variablescontainer_extensions) | `public static class variablesContainer_Extensions ` | Extension methods for the InamedVariablesContainer interface  | 
| [variablesValue ](./fast.core.variablesvalue) | `` | Helping class to get values from an IvariablesContainer easy  Class can be customized by inheritance and virtual elements  | 

---


