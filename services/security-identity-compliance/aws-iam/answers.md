# IAM exercise answers

[Back to the IAM lesson](README.md)

## Exercise answer key

| Case | Expected result | Reason |
| --- | --- | --- |
| A | Allow | `s3:GetObject` matches the action and `reports/weekly.csv` matches the permitted object ARN pattern. |
| B | Implicit deny | The action matches. The object is outside the allowed prefix, so the policy supplies no grant. |
| C | Implicit deny | The object is within the prefix, and the policy grants only `s3:GetObject`. |
| D | Implicit deny | `s3:ListBucket` is a separate permission and applies to the bucket ARN. The example grants only object reads. |

## Knowledge check answers

1. The trust policy controls who can assume the role. The permissions policy grants the role session the S3 action, subject to the other applicable policies and restrictions.
2. Object reads and bucket listing are distinct S3 actions with different resource types. A program that already knows its object key can request that object directly. If discovery is required, consider granting `s3:ListBucket` on the bucket with an appropriate `s3:prefix` condition and verify the listing request includes that prefix.
3. The request is denied. An applicable explicit deny in the bucket policy overrides the identity policy's allow.
4. Assign a workload role with narrowly scoped permissions and use temporary credentials from its AWS runtime. Treat any real credential exposed in a shared file as compromised and revoke or rotate it through the issuer.
