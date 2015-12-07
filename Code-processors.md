# About

Projects based on OWSI-Core, and OWSI-Core itself, use automatically generated code to manipulate data metamodels.

At the moment, there are two metamodels in an application:

 * The bindgen metamodel, which allows us to manipulate objects representing bean properties, and use it to access said properties in java code.
 * The [[QueryDSL]] metamodel, which allows us to manipulate objects representing entity properties, and use it to build JPA queries.

# Troobleshooting

## Cannot find symbol

If you spot errors like this in your maven build:

```
[ERROR] diagnostic: /data/home/ANONYMIZED/Documents/ANONYMIZED/livraison/tmp/ANONYMIZED-core/src/main/java/com/ANONYMIZED/core/business/document/dao/FileDaoImpl.java:17: error: cannot find symbol
import com.ANONYMIZED.core.business.document.model.QDocument;
                                             ^
  symbol:   class QDocument
  location: package com.ANONYMIZED.core.business.document.model
```

... then just ignore these errors. You are in one of these two situations:

 * You generated the bindings for the very first time. In that case, the errors are false positives, and if no other error occurred, the bindings should be generated anyhow.
 * Another error occurred during the generation of bindings. In that case, you should check out the very last error, which should be different and is the real cause of your generation failure.