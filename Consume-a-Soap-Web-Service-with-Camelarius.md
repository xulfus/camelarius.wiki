
## 1. Generate Java Client

We will be using a simple web service from 
http://www.thomas-bayer.com/axis2/services/BLZService?wsdl

1. Save the above wsdl to you project, in `resources/wsdl`
1. Add the following to your project.clj 
```clojure
  :java-source-paths ["src/generated/java"]
  :wsimport {:wsdl-list ["resources/wsdl/BLZService.wsdl"]
             :java-output-directory "src/generated/java"
             :extra-options ["-extension"]}
  :plugins [[lein-wsimport "1.0.0"]]
  :dependencies [[org.clojure/clojure "1.6.0"]
                 [org.apache.camel/camel-cxf "2.11.0"]                 
                 [camelarius "0.4.2"]]       
```
See https://github.com/klauern/lein-wsimport

1. Run `lein do wsimport, javac`
1. You should have the necessary java files under `src/generated/java` and class files under `target/classes`
```
BLZService.java
BLZServicePortType.java
DetailsType.java
GetBankResponseType.java
GetBankType.java
ObjectFactory.java
package-info.java
```
> **Note** If you're running java 8 (you are, aren't you?), you may need to create a file named `jaxp.properties` under `/path/to/jdk1.8.0/jre/lib` and then write this line in it:

>     javax.xml.accessExternalSchema = all

> Otherwise you may get an ugly exception about the schema validation.

## 2. Test It with a Route

Create a clojure test file:
```clojure
(ns my-project.core-test
  (:require [clojure.test :refer :all]
            [clojure.pprint :refer :all]
            [camelarius.core :refer :all]
            [camelarius.util :refer :all]
            [camelarius.test-util :refer :all])
  (:import [com.thomas_bayer.blz GetBankType]))

(deftest call-blz-soap
  (let [context (make-context)
       produce (make-producer context)
       mock-dest (make-endpoint context "mock:dest")]
   (defroute context
     (from "direct:source")
     (process (processor (let [blz (get-body ex)  
                               req (GetBankType.)]
                           (.setBlz req blz)
                           req)))
     (to (str "cxf://http://www.thomas-bayer.com/axis2/services/BLZService" 
              "?serviceClass=com.thomas_bayer.blz.BLZServicePortType"))
     (wire-tap "seda:disp")
     (to "mock:dest"))

   (defroute context
     (from "seda:disp")
     (process (processor (pprint (-> (get-body ex)
                                     first
                                     bean)))))
                                     
   (produce "direct:source" "37069521")
   
   (Thread/sleep 100) ; wait for the wire-tap

   (is (received-counter mock-dest) 1)))

```

Run with `lein test`

You should see something like this:
```
INFO: Creating Service {http://thomas-bayer.com/blz/}BLZServicePortTypeService from class com.thomas_bayer.blz.BLZServicePortType
{:plz "40769",
 :ort "Monheim am Rhein",
 :class com.thomas_bayer.blz.DetailsType,
 :bic "GENODED1MNH",
 :bezeichnung "Raiffeisenbank Rhein-Berg"}
 
Ran 1 tests containing 1 assertions.
0 failures, 0 errors. 
```

That's it! So what happened?

* We create the soap request (of type `com.thomas_bayer.blz.GetBankType`).
```clojure
     (process (processor (let [blz (get-body ex)  
                               req (GetBankType.)]
                           (.setBlz req blz)
                           req)))
```
* Call the web service. Camel Magic&#8482; creates a client from the cxf endpoint url.
```clojure
     (to (str "cxf://http://www.thomas-bayer.com/axis2/services/BLZService" 
              "?serviceClass=com.thomas_bayer.blz.BLZServicePortType"))
```
* Create a wire-tap for logging 
```
    (wire-tap "seda:disp")
```
* send the response downstream
```
    (to "mock:dest")
```

The payload is an `org.apache.cxf.message.MessageContentsList`. 
You can access the actual message with `(first (get-body ex))` in a processor. 
Turn that into a map with `bean`.
```clojure
     (process (processor (pprint (-> (get-body ex)
                                     first
                                     bean)))))
```