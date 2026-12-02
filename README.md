# s3-tables-tf

Terraform + Terragrunt example for **Amazon S3 Tables** (managed Apache Iceberg tables in S3), plus the
Glue Data Catalog integration that lets Athena and other AWS analytics services query them.

> This is a reference, not a template. If you reuse it, follow your own org's layout and supported
> Terraform/provider versions. [CLAUDE.md](CLAUDE.md) has the version compatibility table and gotchas.

Nothing is deployed right now (it was applied, tested, then destroyed).

## What it creates

Two Terragrunt units in `live/dev/us-east-1/`:

| Unit | Creates | AWS provider |
|---|---|---|
| `s3-tables` | Table bucket `neel-dev-iceberg`, namespace `demo_neel`, Iceberg table `events` (4 columns) | 6.33.0 |
| `analytics-integration` | Glue catalog `s3tablescatalog`, so Athena, Redshift, EMR, Glue, Firehose and QuickSight can see every table bucket in the account and Region | 6.73.0 |

## Prerequisites

- Terraform >= 1.5.7
- Terragrunt 1.x
- AWS credentials for the target account

## Deploy

```bash
cd live/dev/us-east-1/s3-tables
terragrunt plan
terragrunt apply

cd ../analytics-integration
terragrunt plan
terragrunt apply
```

State is stored locally as `terraform.tfstate` in each unit folder (git-ignored). Only one person should
apply at a time, and you should back up the state files.

## Make changes

| To change | Do this |
|---|---|
| Bucket name, namespaces, tables, columns | Edit `live/dev/us-east-1/s3-tables/terragrunt.hcl` |
| Use your own KMS key instead of SSE-S3 | Add `create_kms_key = true` (or `kms_key_arn = "..."`) to that file's `inputs`. Only new tables use it. |
| Add an environment or Region | Copy `live/dev/us-east-1/`, then update `region.hcl` and the inputs |

## Add and query data

You cannot upload files in the console. Write rows with an Iceberg engine:

- **Athena:** choose catalog `s3tablescatalog/neel-dev-iceberg` and database `demo_neel`, then run
  `INSERT INTO events VALUES (...)` and `SELECT * FROM events`.
- **PyIceberg, Spark or Trino:** use the Iceberg REST endpoint `https://s3tables.us-east-1.amazonaws.com/iceberg`,
  with the table bucket ARN as the warehouse and `s3tables` as the SigV4 signing name.

## Tear down

```bash
cd live/dev/us-east-1/analytics-integration && terragrunt destroy
cd ../s3-tables && terragrunt destroy
```

You can't delete a table bucket from the console. After you delete it, the bucket name stays blocked for
about 8 minutes before you can create it again.
