This tutorial shows a clojure.test user how to migrate to Midje. That migration can be gradual: Midje coexists with clojure.test, so you can use both at the same time, even in the same file.

### A sample project

If you want to follow along with this tutorial, you can fetch this project:

```bash
% git clone git@github.com:marick/midje-clojure-test-tutorial.git
```

The project is about a whimsical little function called `migrate` that "moves" key/value pairs from one map to another. Migrate calls are written left to right: `(migrate left-map :key-to-migrate right-map)`, and the result is a description of the two new maps plus a set (to be described later):

```clojure
user=> (migrate {:KEY 1} :KEY {})
{:new-left {}, :clashes #{}, :new-right {:KEY 1}}
```


You can migrate more than one key:

```clojure
user=> (migrate {:stay 1, :MOVE-THIS 2, :AND-THIS 3} :MOVE-THIS :AND-THIS {})
{:new-left {:stay 1}, :clashes #{}, :new-right {:MOVE-THIS 2, :AND-THIS 3}}
```


In the case of key clashes, the migration isn't done and the clashing keys are noted:

```clojure
user=> (migrate {:*clash* "stays", :MOVE 2} :*clash* :MOVE {:*clash* "also* stays"})
{:new-left {:*clash* "stays"}, 
 :clashes #{:*clash*}, 
 :new-right {:MOVE 2, :*clash* "also* stays"}}
```

### Tests and facts

`migrate` has tests. You can find their source [here](https://github.com/marick/midje-clojure-test-tutorial/blob/master/migration/test/migration/core_test.clj). Here are the first two of them:

```clojure

(deftest migration
  (testing "Migration produces a new left and right map"
    (is (= {:new-left {} :clashes #{} :new-right {:a 1}}
           (migrate {:a 1} :a {}))))
  (testing "multiple keys can be moved at once"
    (is (= {:new-left {} :clashes #{} :new-right {:a 1 :b 2}}
           (migrate {:a 1, :b 2} :a :b {})))))
```

We're going to translate those tests into Midje notation. To do that, you need to add Midje to your project.clj: `[midje "1.5.0"]`. Midje typically goes in the `:dev` dependencies. The tutorial project.clj already has Midje added.

You then use `midje.sweet` in your namespace:

