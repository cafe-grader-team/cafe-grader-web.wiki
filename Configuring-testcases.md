# Editing testcase's configuration

Each testcase has several properties.
* `num`: is the numbering of each testcase. Testcases in the same group is sorted by this value.
* `code_name`: is the name of the testcase. This is usually derived from the filename of the testcase when importing.
* `group`: is the group numbering of the testcase. Testcases having the same group will be grouped together.
* `group_name`: is just a naming of the group. Be noted that this value is not used in grouping. Only *group* value is used. Testcases from different groups can have the same group_name without any problem.
* `weight`: is maybe the most important value. This is the weight of this testcase.

To set weight, group_name or group of the testcase, we can use testcase params setting. Input the parameter setting command into the parameter textbox and click `set`. The parameter must follow a specific form. The most basic form is an array following the format of IOI CMS (https://cms.readthedocs.io/en/v1.4/Score%20types.html#groupmin). For example, `[w1, w2, ..., wk]` will set the weight of the first testcase to `w1` and the second testcase to `w2` and so on. Another form is a counting form, `[[c1,w1],[c2,w2],...,[ck,wk]]` which set the first `c1` testcases with weight `w1` and the next `c2` testcases with the weight `w2`. The counting form is convenient when we want to set multiple testcases with the same value.

The same format can be used to set the `group` and `group_name` by using JSON object string as a parameter. The key must be either "weight", "group", "group_name" and the value is the parameter array described earlier. For example, `[10, 20, 30]` parameters array which set the first three testcases with the weight of 10, 20 and 30 respectively has the same effect as `{"weight": [10, 20, 30]}`. See the example section for more detail`

# Example

* The parameter of `[10,10,10,20,20]` sets the first three testcases with weight 10 and the next twos with 20. The rest of the testcases are ignored.
* Using the counting form, the previous parameter can be written as `[[10,3], [20,2]]`.
* In fact, we can combined the two forms, e.g., `[10,10,10, [20,2]]`.
* `{"weight": [[10,3],[20,2]]}` have the same effect as the previous example. This one uses JSON object and use the counting form.
* For JSON, we can combined multiple parameter strings. E.g., `{"group": [1,1,1], "weight": [[10,3],[20,2]]}` sets the first three testcase with the weight `10` and also combine them into the same group numbered `1`.
* When setting the group_name, the value must be quoted. `{"group_name": [["somchai",4]]}` sets the first four testcases to have group_name of "somchai".


