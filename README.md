# Serverless Static Website Hosting on AWS

A hands-on cloud project to host my personal portfolio using Amazon S3, CloudFront, Origin Access Control (OAC) and AWS WAF, without provisioning or managing web servers.

## Project objective

Deploy a secure static website with private object storage, global content delivery, HTTPS and basic web application protection.

- **AWS deployment:** [View portfolio](https://d1vl9p6u42m62a.cloudfront.net/)
- **Existing portfolio:** [GitHub Pages](https://geekmeena.github.io/)

## Architecture

```mermaid
flowchart LR
    U["Users / Browser"]
    subgraph AWS["AWS Cloud"]
        direction LR
        W["AWS WAF<br/>Core protections"]
        CF["Amazon CloudFront<br/>CDN + default HTTPS"]
        R["Route 53<br/>Optional custom DNS"]
        A["AWS Certificate Manager<br/>Optional custom TLS"]
        subgraph REG["AWS Region"]
            S3["Amazon S3<br/>Private HTML, CSS, JS files"]
        end
        W -->|Inspect requests| CF
        CF -->|OAC: signed origin requests| S3
        R -.->|DNS alias| CF
        A -.->|Custom certificate| CF
    end
    U -->|HTTPS| CF
    U -.->|Custom DNS lookup| R
    classDef edge fill:#7042ba,color:#fff,stroke:#56309a
    classDef storage fill:#438421,color:#fff,stroke:#32651a
    classDef security fill:#ba2844,color:#fff,stroke:#981e36
    classDef optional fill:#f3f4f6,color:#374151,stroke:#9ca3af,stroke-dasharray: 5 4
    class CF edge
    class S3 storage
    class W security
    class R,A optional
```

Solid lines represent the implemented deployment; dashed lines represent the optional custom-domain extension studied theoretically. The website has no backend server or database.

## Implementation

| Step | Action | Purpose | Status |
| --- | --- | --- | --- |
| 1 | Prepare HTML, CSS and JavaScript files | Create the static portfolio content. | Completed |
| 2 | Create an S3 bucket and enable Block Public Access | Store website files privately. | Completed |
| 3 | Upload the website files at the bucket root | Make the content available to the authorised origin client. | Completed |
| 4 | Create a CloudFront distribution with S3 as the origin | Deliver and cache website content globally. | Completed |
| 5 | Configure OAC and the S3 bucket policy | Allow CloudFront to read files without public bucket access. | Completed |
| 6 | Set the default root object to `index.html` | Load the homepage automatically. | Completed |
| 7 | Check AWS WAF core protections | Protect against common malicious web requests. | Enabled |
| 8 | Test the CloudFront URL and direct S3 object URL | Confirm that the site loads via CloudFront and direct anonymous S3 access is denied. | Passed |

## Security configuration

- **S3 Block Public Access:** prevents public permissions on website files.
- **Origin Access Control (OAC):** authenticates CloudFront's access to the S3 origin.
- **HTTPS:** the default CloudFront domain uses an AWS-managed TLS certificate.
- **AWS WAF:** core protections are enabled to inspect and block common malicious requests.

## Optional custom domain (theory)

I chose not to purchase a custom domain for this learning project.

1. Register a domain using Route 53 or another registrar.
2. Request a public certificate in ACM in `us-east-1` and validate domain ownership using DNS.
3. Add the alternate domain name and attach the certificate in CloudFront.
4. Create a Route 53 A alias record pointing to the CloudFront distribution (and an AAAA alias if IPv6 is enabled).

## Updating website content

1. Update the HTML, CSS or JavaScript files locally.
2. Upload the updated files to S3 using the same object names.
3. In CloudFront, open the **Invalidations** tab and create an invalidation for `/*` (or only the affected paths).
4. Wait for completion and reload the website.

Cache invalidation removes outdated edge-cache copies, not the original S3 files. This is the update procedure studied for future website changes.

## AWS and Azure service comparison

| Purpose | AWS | Azure |
| --- | --- | --- |
| Object storage | Amazon S3 | Azure Blob Storage |
| Global content delivery | Amazon CloudFront | Azure Front Door |
| Private origin access | Origin Access Control | Azure Private Link / Private Endpoint (similar goal, different mechanism) |
| DNS | Amazon Route 53 | Azure DNS |
| Custom-domain TLS certificate | AWS Certificate Manager | Azure Front Door managed certificate |
| Web application protection | AWS WAF | Azure WAF |
| Cache refresh | CloudFront invalidation | Azure Front Door cache purge |

Azure services are included for theoretical comparison. Private Link for an Azure Storage static website origin requires Azure Front Door Premium.

## Key learnings

- Static website hosting without managing servers.
- Object storage and private origin access.
- Content delivery networks, edge caching and cache invalidation.
- HTTPS and web application firewall protection.
- Custom domains and DNS configuration concepts.
- Equivalent AWS and Azure services.

## Author

Meenakshi Sharma — Cloud and DevOps Engineer
