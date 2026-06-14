# JSONUtils 重复键冲突处理

> **Workspace:** /home/jiangyong/ws/bytedance/solo0601/JY-074/JY-074-27

---

**User**

在 JSONUtils.readKeyedValues3D() 中，当 JSON 字符串包含重复的 rowKey 或 columnKey 时，后续数据静默覆盖先前数据而不抛出异常或发出警告。请添加重复键检测逻辑，提供可配置的冲突处理策略（DuplicateKeyPolicy 枚举：OVERWRITE 覆盖、SUM 求和、ERROR 抛异常），默认策略为 ERROR 以确保数据完整性。

**Assistant**

Let me also check the `StandardCategoryDataset3D` to understand how values are added:

Now I have a clear understanding of the codebase. Let me create a plan and implement the changes.


Now let me implement the changes. I'll add the `DuplicateKeyPolicy` enum and modify the `readKeyedValues3D` methods.



Now let me modify the `readKeyedValues3D` methods. First, I'll update the String version and add the overloaded method with policy:



Now let me check if there are any other references to the old `processSeries` method signature, and verify the code compiles:



Good, `processSeries` is only used internally. Now let me update the todo list and check the build system to run tests:





Now let me add unit tests for all the new functionality:







Now let me add the test methods for duplicate key detection:








Now let me check the build system and run the tests:










It's a Maven project. Let me run the tests:











I see several issues. Let me fix them:

1. `dataset.getValue()` throws when the series doesn't exist yet
2. Column key deduplication causes value count mismatch
3. Need to properly handle duplicate detection at the cell level

Let me look at the `DefaultKeyedValues3D` to understand the API better:









I see the issues. Let me fix them:

1. `dataset.getValue()` throws when keys don't exist
2. Deduplicating key lists causes value count mismatch

Let me fix the implementation:











Now let me fix the implementation. I'll:
1. Remove the `deduplicateKeyList` calls (they cause value count mismatch)
2. Fix the `getValue` call to handle non-existent keys
3. Keep key-level duplicate checks for ERROR policy
4. Cell-level handling for value conflicts












Now let me fix the `getValue` call in `processSeries` to handle non-existent keys:













Now let me add the `getExistingValue` helper method and remove the unused `deduplicateKeyList` method:















Now let me run the tests again to see if the fixes work:
















All tests pass! Let me run the full test suite to make sure we haven't broken anything else:

















All tests pass! Let me update the todo list:



















已完成 `JSONUtils.readKeyedValues3D()` 的重复键检测功能。以下是实现摘要：

## 主要变更

### 1. 新增 `DuplicateKeyPolicy` 枚举
位于 [JSONUtils.java](file:///home/jiangyong/ws/bytedance/solo0601/JY-074/JY-074-27/src/main/java/org/jfree/chart3d/data/JSONUtils.java#L67-L83)，包含三种策略：
- **`OVERWRITE`**：后续数据覆盖先前数据（原有行为）
- **`SUM`**：对重复键对应的值求和
- **`ERROR`**：遇到重复键时抛出 `RuntimeException`

### 2. 新增重载方法
- [`readKeyedValues3D(String json, DuplicateKeyPolicy policy)`](file:///home/jiangyong/ws/bytedance/solo0601/JY-074/JY-074-27/src/main/java/org/jfree/chart3d/data/JSONUtils.java#L421-L434)
- [`readKeyedValues3D(Reader reader, DuplicateKeyPolicy policy)`](file:///home/jiangyong/ws/bytedance/solo0601/JY-074/JY-074-27/src/main/java/org/jfree/chart3d/data/JSONUtils.java#L471-L553)

原有无参方法默认使用 `ERROR` 策略，确保数据完整性。

### 3. 三层重复键检测
- **`rowKeys` 列表**：检测重复的行键
- **`columnKeys` 列表**：检测重复的列键
- **`data` 列表中的 `seriesKey`**：检测重复的系列键
- **单元格级别**：在 `processSeries` 中逐单元格检测值冲突，根据策略进行覆盖/求和/抛异常

### 4. 新增单元测试
在 [JSONUtilsTest.java](file:///home/jiangyong/ws/bytedance/solo0601/JY-074/JY-074-27/src/test/java/org/jfree/chart3d/data/JSONUtilsTest.java) 中新增 9 个测试用例，覆盖所有策略和场景。

所有测试均已通过（全量测试套件 0 失败）。

---

