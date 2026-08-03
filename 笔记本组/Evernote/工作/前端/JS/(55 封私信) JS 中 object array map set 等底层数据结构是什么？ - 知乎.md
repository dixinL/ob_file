---
source: https://www.zhihu.com/question/323185102
---


[貘吃馍香](https://www.zhihu.com/people/tapir)

前端开发话题下的优秀答主

39 人赞同了该回答

额……通过系统推送进来的……

这种问题好像知乎自己就有，比如 [https://zhuanlan.zhihu.com/p/26169639...](https://zhuanlan.zhihu.com/p/26169639) 这个

其实看看 v8 代码也行啊，里面注释也挺清楚的了，记得贴过的说。

都是从引擎层的 Object 类来的，然后 HeapObject 往下派生，注释写的挺全的了。

[https://cs.chromium.org/chromium/src/v8/src/objects.h?type=cs&sq=package:chromium&g=0&l=34​cs.chromium.org/chromium/src/v8/src/objects.h?type=cs&sq=package:chromium&g=0&l=34](https://link.zhihu.com/?target=https%3A//cs.chromium.org/chromium/src/v8/src/objects.h%3Ftype%3Dcs%26sq%3Dpackage%3Achromium%26g%3D0%26l%3D34)

    // Most object types in the V8 JavaScript are described in this file.
    //
    // Inheritance hierarchy:
    // - Object
    //   - Smi          (immediate small integer)
    //   - HeapObject   (superclass for everything allocated in the heap)
    //     - JSReceiver  (suitable for property access)
    //       - JSObject
    //         - JSArray
    //         - JSArrayBuffer
    //         - JSArrayBufferView
    //           - JSTypedArray
    //           - JSDataView
    //         - JSBoundFunction
    //         - JSCollection
    //           - JSSet
    //           - JSMap
    //         - JSStringIterator
    //         - JSSetIterator
    //         - JSMapIterator
    //         - JSWeakCollection
    //           - JSWeakMap
    //           - JSWeakSet
    //         - JSRegExp
    //         - JSFunction
    //         - JSGeneratorObject
    //         - JSGlobalObject
    //         - JSGlobalProxy
    //         - JSValue
    //           - JSDate
    //         - JSMessageObject
    //         - JSModuleNamespace
    //         - JSV8BreakIterator     // If V8_INTL_SUPPORT enabled.
    //         - JSCollator            // If V8_INTL_SUPPORT enabled.
    //         - JSDateTimeFormat      // If V8_INTL_SUPPORT enabled.
    //         - JSListFormat          // If V8_INTL_SUPPORT enabled.
    //         - JSLocale              // If V8_INTL_SUPPORT enabled.
    //         - JSNumberFormat        // If V8_INTL_SUPPORT enabled.
    //         - JSPluralRules         // If V8_INTL_SUPPORT enabled.
    //         - JSRelativeTimeFormat  // If V8_INTL_SUPPORT enabled.
    //         - JSSegmentIterator     // If V8_INTL_SUPPORT enabled.
    //         - JSSegmenter           // If V8_INTL_SUPPORT enabled.
    //         - WasmExceptionObject
    //         - WasmGlobalObject
    //         - WasmInstanceObject
    //         - WasmMemoryObject
    //         - WasmModuleObject
    //         - WasmTableObject
    //       - JSProxy
    //     - FixedArrayBase
    //       - ByteArray
    //       - BytecodeArray
    //       - FixedArray
    //         - FrameArray
    //         - HashTable
    //           - Dictionary
    //           - StringTable
    //           - StringSet
    //           - CompilationCacheTable
    //           - MapCache
    //         - OrderedHashTable
    //           - OrderedHashSet
    //           - OrderedHashMap
    //         - FeedbackMetadata
    //         - TemplateList
    //         - TransitionArray
    //         - ScopeInfo
    //         - ModuleInfo
    //         - ScriptContextTable
    //         - ClosureFeedbackCellArray
    //       - FixedDoubleArray
    //     - Name
    //       - String
    //         - SeqString
    //           - SeqOneByteString
    //           - SeqTwoByteString
    //         - SlicedString
    //         - ConsString
    //         - ThinString
    //         - ExternalString
    //           - ExternalOneByteString
    //           - ExternalTwoByteString
    //         - InternalizedString
    //           - SeqInternalizedString
    //             - SeqOneByteInternalizedString
    //             - SeqTwoByteInternalizedString
    //           - ConsInternalizedString
    //           - ExternalInternalizedString
    //             - ExternalOneByteInternalizedString
    //             - ExternalTwoByteInternalizedString
    //       - Symbol
    //     - Context
    //       - NativeContext
    //     - HeapNumber
    //     - BigInt
    //     - Cell
    //     - DescriptorArray
    //     - PropertyCell
    //     - PropertyArray
    //     - Code
    //     - AbstractCode, a wrapper around Code or BytecodeArray
    //     - Map
    //     - Oddball
    //     - Foreign
    //     - SmallOrderedHashTable
    //       - SmallOrderedHashMap
    //       - SmallOrderedHashSet
    //     - SharedFunctionInfo
    //     - Struct
    //       - AccessorInfo
    //       - AsmWasmData
    //       - PromiseReaction
    //       - PromiseCapability
    //       - AccessorPair
    //       - AccessCheckInfo
    //       - InterceptorInfo
    //       - CallHandlerInfo
    //       - EnumCache
    //       - TemplateInfo
    //         - FunctionTemplateInfo
    //         - ObjectTemplateInfo
    //       - Script
    //       - DebugInfo
    //       - BreakPoint
    //       - BreakPointInfo
    //       - StackFrameInfo
    //       - StackTraceFrame
    //       - SourcePositionTableWithFrameCache
    //       - CodeCache
    //       - PrototypeInfo
    //       - Microtask
    //         - CallbackTask
    //         - CallableTask
    //         - PromiseReactionJobTask
    //           - PromiseFulfillReactionJobTask
    //           - PromiseRejectReactionJobTask
    //         - PromiseResolveThenableJobTask
    //       - Module
    //       - ModuleInfoEntry
    //     - FeedbackCell
    //     - FeedbackVector
    //     - PreparseData
    //     - UncompiledData
    //       - UncompiledDataWithoutPreparseData
    //       - UncompiledDataWithPreparseData
    //
    // Formats of Object::ptr_:
    //  Smi:        [31 bit signed int] 0
    //  HeapObject: [32 bit direct pointer] (4 byte aligned) | 01

之后看 [https://cs.chromium.org/chromium/src/v8/src/objects/map.h?type=cs&g=0&l=98...](https://link.zhihu.com/?target=https%3A//cs.chromium.org/chromium/src/v8/src/objects/map.h%3Ftype%3Dcs%26g%3D0%26l%3D98)

每个 heap object 都有个 map 来记录相关信息。

    // All heap objects have a Map that describes their structure.
    //  A Map contains information about:
    //  - Size information about the object
    //  - How to iterate over an object (for garbage collection)
    //
    // Map layout:
    // +---------------+---------------------------------------------+
    // |   _ Type _    | _ Description _                             |
    // +---------------+---------------------------------------------+
    // | TaggedPointer | map - Always a pointer to the MetaMap root  |
    // +---------------+---------------------------------------------+
    // | Int           | The first int field                         |
    //  `---+----------+---------------------------------------------+
    //      | Byte     | [instance_size]                             |
    //      +----------+---------------------------------------------+
    //      | Byte     | If Map for a primitive type:                |
    //      |          |   native context index for constructor fn   |
    //      |          | If Map for an Object type:                  |
    //      |          |   inobject properties start offset in words |
    //      +----------+---------------------------------------------+
    //      | Byte     | [used_or_unused_instance_size_in_words]     |
    //      |          | For JSObject in fast mode this byte encodes |
    //      |          | the size of the object that includes only   |
    //      |          | the used property fields or the slack size  |
    //      |          | in properties backing store.                |
    //      +----------+---------------------------------------------+
    //      | Byte     | [visitor_id]                                |
    // +----+----------+---------------------------------------------+
    // | Int           | The second int field                        |
    //  `---+----------+---------------------------------------------+
    //      | Short    | [instance_type]                             |
    //      +----------+---------------------------------------------+
    //      | Byte     | [bit_field]                                 |
    //      |          |   - has_non_instance_prototype (bit 0)      |
    //      |          |   - is_callable (bit 1)                     |
    //      |          |   - has_named_interceptor (bit 2)           |
    //      |          |   - has_indexed_interceptor (bit 3)         |
    //      |          |   - is_undetectable (bit 4)                 |
    //      |          |   - is_access_check_needed (bit 5)          |
    //      |          |   - is_constructor (bit 6)                  |
    //      |          |   - has_prototype_slot (bit 7)              |
    //      +----------+---------------------------------------------+
    //      | Byte     | [bit_field2]                                |
    //      |          |   - is_extensible (bit 0)                   |
    //      |          |   - is_prototype_map (bit 1)                |
    //      |          |   - is_in_retained_map_list (bit 2)         |
    //      |          |   - elements_kind (bits 3..7)               |
    // +----+----------+---------------------------------------------+
    // | Int           | [bit_field3]                                |
    // |               |   - enum_length (bit 0..9)                  |
    // |               |   - number_of_own_descriptors (bit 10..19)  |
    // |               |   - is_dictionary_map (bit 20)              |
    // |               |   - owns_descriptors (bit 21)               |
    // |               |   - has_hidden_prototype (bit 22)           |
    // |               |   - is_deprecated (bit 23)                  |
    // |               |   - is_unstable (bit 24)                    |
    // |               |   - is_migration_target (bit 25)            |
    // |               |   - is_immutable_proto (bit 26)             |
    // |               |   - new_target_is_base (bit 27)             |
    // |               |   - may_have_interesting_symbols (bit 28)   |
    // |               |   - construction_counter (bit 29..31)       |
    // |               |                                             |
    // +*************************************************************+
    // | Int           | On systems with 64bit pointer types, there  |
    // |               | is an unused 32bits after bit_field3        |
    // +*************************************************************+
    // | TaggedPointer | [prototype]                                 |
    // +---------------+---------------------------------------------+
    // | TaggedPointer | [constructor_or_backpointer]                |
    // +---------------+---------------------------------------------+
    // | TaggedPointer | If Map is a prototype map:                  |
    // |               |   [prototype_info]                          |
    // |               | Else:                                       |
    // |               |   [raw_transitions]                         |
    // +---------------+---------------------------------------------+
    // | TaggedPointer | [instance_descriptors]                      |
    // +*************************************************************+
    // ! TaggedPointer ! [layout_descriptors]                        !
    // !               ! Field is only present if compile-time flag  !
    // !               ! FLAG_unbox_double_fields is enabled         !
    // !               ! (basically on 64 bit architectures)         !
    // +*************************************************************+
    // | TaggedPointer | [dependent_code]                            |
    // +---------------+---------------------------------------------+

[发布于 2019-05-07 18:11](https://www.zhihu.com/question/323185102/answer/675585458)


[吃草莓的garr](https://www.zhihu.com/people/jia-er-ling-si)


看电影

7 人赞同了该回答

这个问题很复杂啊

所有js对象都是基于一个名为HeapObject的类生成的。生成对象的时候，引擎通过这个类向Heap申请空间。这个分配过程基本都是引擎自己实现，而不会调用malloc，因为要实现精确GC

对象的储存结构就是分为几块，一个头部信息，一个属性块，存的是k-v值形式的集合，一个是元素块，按照内存的结构存储的真正数组。

![](./_resources/(55_封私信)_JS_中_object_array_map_set_等底层数据结构是什么？_-_知乎/v2-d63890951fade7811f8364f076a572a1_r.jpg)

大概这样，js不同对象对你来说只是使用方式不同，底层的创建过程和释放过程都是统一

这个东西想要详细认知，你要了解C++，至少了解到分配器。了解GC。引擎源码里面大概objects.h，heap.h，spaces.h，handles.h这几个类相关的能看个大概就完全清楚了。

[编辑于 2019-05-07 13:49](https://www.zhihu.com/question/323185102/answer/675268654)


[A-yon](https://www.zhihu.com/people/hyurl)

Web 爱好者，GitHub 与知乎专栏: hyurl

1 人赞同了该回答

我只能简单的说，object 就是哈希表，array 是在 object 的基础上继续封装而实现的，至于 map 和 set，则是在 array 的基础上又继续封装而实现的。至于线程安全，这个是说不准的，即使 js 没有多线程，协程和异步都会导致线程不安全

[发布于 2019-05-06 22:02](https://www.zhihu.com/question/323185102/answer/674644170)


[浠洛](https://www.zhihu.com/people/huo-hao-kan)

java初学者

### Map的基本操作

    //1) 定义Map保存< 学生姓名, 成绩>, 第一个数据学生姓名称为键, 第二个数据成绩称为值; 在定义Map时,通过泛型指定键值的数据类型;  Map是一个接口需要赋值实现类对象
            Map<String, Integer>  map = new HashMap<>();
    
            //2) put( key, value)添加数据
            map.put("zhangsan", 90);
            map.put("lisi", 60);
            map.put("wangwu", 80);
            map.put("zhaoliu", 70);
            //直接打印map会调用map引用 的HashMap对象的toString()方法
            //Map集合存储顺序与添加顺序可能不一样
            System.out.println(map);
            //{lisi=60, zhaoliu=70, zhangsan=90, wangwu=80}
    
            ///注意: Map的键不允许重复, 在put(k,v)添加键值对时, 如果键k已存在,会使用新的value值替换原来的值, 并返回旧的value值
            Integer old = map.put("zhangsan", 89);
            System.out.println( old );  //90
            System.out.println(map);
            //{lisi=60, zhaoliu=70, zhangsan=89, wangwu=80}
            //put(k,v)添加数据时, 如果map中不包含k键,即这是第一次添加方法返回null
            old = map.put("chenqi", 50);
            System.out.println( old );
            System.out.println( map );
            //{lisi=60, zhaoliu=70, zhangsan=89, wangwu=80, chenqi=50}
    
            //3) 判断
            //查看是否存在姓名为zhaosi的同学, 姓名是以键的身份存在的, 调用containsKey(k)方法
            System.out.println( map.containsKey("zhaosi"));     //false
            System.out.println( map.containsKey("lisi"));   //true
            //查看是否存在成绩为100分的同学, 成绩是以值的身份存在的, 调用containsValue(v)方法
            System.out.println( map.containsValue(100));    //false
            System.out.println(map.containsValue(60));      //true
            //查看wangwu同学的成绩, 调用 get(key) 返回键的值
            System.out.println( map.get("wangwu"));     //80
            System.out.println( map.get("feifei"));     //null,  键不存在
    
            //4) 替换, 把chenqi同学的成绩修改为55,  调用replace(key, newValue)方法, 返回旧的value值
            old = map.replace("chenqi", 55);
            System.out.println( old );  //50
            System.out.println( map );
            //put(k,v)本职工作是添加键值对, 当k键已存在时,就是replace替换功能;  replace()本职工作是替换,前提是k键已存在,  如果键不存在则替换失败
    
            //5) 删除zhangsan, 调用remove( key )方法,返回删除键值对的value值
            old = map.remove("zhangsan");
            System.out.println( old );  //89
            System.out.println(map);    //{lisi=60, zhaoliu=70, wangwu=80, chenqi=55}
    
            //6) 查看所有同学的姓名 , 调用keySet()返回所有的键
            Set<String> keySet = map.keySet();
            System.out.println( keySet );   //[lisi, zhaoliu, wangwu, chenqi]
            //查看所有同学的成绩, 调用values()返回所有的值
            Collection<Integer> values = map.values();
            System.out.println( values );    //[60, 70, 80, 55]
            //查看同学姓名与成绩, 调用entrySet()方法, Entry就是一个键值对, Entry是Map接口中的一个内部接口,类型为: Map.Entry<String,Inteter>.  将来遇到 类名1.类名2 形式时,说明类名2是类名1 的内部类
            Set<Map.Entry<String, Integer>> entrySet = map.entrySet();
            System.out.println( entrySet );

[发布于 2021-12-12 20:31](https://www.zhihu.com/question/323185102/answer/2267938753)
