We'd like to investigate an issue an architect encountered with a customer where a created commercetools **Custom Type** was not working as expected.

The output of this task should be documentation on how the custom terraform provider's `go` code is able to deal with the problem of updating a ct **Custom Type** resource, or a new task addressing this issue.

Expected: some changes to a resource when running `terraform plan`
Actual: no change when running `terraform plan` (or, the resource gets re-created, which, if true, seems inefficient).