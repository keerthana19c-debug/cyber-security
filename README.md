# track : cloud-security
# CloudLens

**CloudLens** is an open-source visibility tool built for Red Teamers, penetration testers, and security professionals who need a fast, clear view into AWS cloud workloads. It aggregates configuration and service data across multiple AWS regions into a single region-wise dashboard — helping offensive security teams map cloud attack surfaces efficiently, without ever touching write permissions.

Inspired by tools like [ScoutSuite](https://github.com/nccgroup/ScoutSuite) and [Prowler](https://github.com/prowler-cloud/prowler), CloudLens focuses on speed and clarity: point it at an AWS account with read-only credentials, and get a visual map of what's actually running.

---

## ✨ Features

- **Multi-service discovery** — Surfaces active resources across:
  - EC2 (instances, security groups, VPCs)
  - S3 (buckets, public access settings)
  - IAM (users, roles, policies, permissions)
  - CloudTrail (logging status, trails)
  - RDS (database instances, exposure)
  - Lambda (functions, triggers, permissions)
  - KMS (keys, key policies)
  - AWS Config (rules, compliance status)
  - GuardDuty (findings, detector status)
- **Multi-region scanning** — Aggregates data across all enabled AWS regions in one pass
- **Read-only by design** — Requires only read-only AWS credentials; CloudLens never creates, modifies, or deletes cloud resources
- **Region-wise dashboard** — Clean, visual breakdown of what's deployed where, built for quickly mapping an attack surface
- **Built for offensive security workflows** — Designed with red team and pentest engagement pacing in mind

---

## 🧱 Tech Stack

| Layer      | Technology                  |
|------------|------------------------------|
| Frontend   | React                        |
| Backend    | Node.js                      |
| Cloud SDK  | AWS SDK for JavaScript (v3)  |

---

## ⚠️ Legal & Ethical Use

CloudLens is intended **only** for use against AWS accounts and environments you own, or for which you have **explicit, documented authorization** to test (e.g. a signed penetration testing agreement or red team engagement scope). Unauthorized access to computer systems, including cloud infrastructure, is illegal in most jurisdictions.

The maintainers of this project are not responsible for misuse of this tool. Always operate within the bounds of your engagement's rules of engagement (RoE) and applicable law.

---

## 🔑 Prerequisites

- Node.js (v18 or later recommended)
- npm or yarn
- An AWS account with a read-only IAM user or role, using a policy such as AWS-managed `ReadOnlyAccess` or `SecurityAudit`
- AWS credentials configured locally (via `~/.aws/credentials`, environment variables, or an assumed role)

---

## 🚀 Installation

```bash
# Clone the repository
git clone https://github.com/<your-org>/CloudLens.git
cd CloudLens

# Install backend dependencies
cd server
npm install

# Install frontend dependencies
cd ../client
npm install
```

---

## ⚙️ Configuration

Create a `.env` file in the `server` directory with your read-only AWS credentials:

```env
AWS_ACCESS_KEY_ID=your-read-only-access-key
AWS_SECRET_ACCESS_KEY=your-read-only-secret-key
AWS_DEFAULT_REGION=us-east-1
```

> **Tip:** Prefer scoped IAM roles or temporary credentials (via `aws sts assume-role`) over long-lived static keys wherever possible.

---

## ▶️ Usage

Start the backend API server:

```bash
cd server
npm start
```

Start the frontend dashboard:

```bash
cd client
npm start
```

By default, the dashboard will be available at `http://localhost:3000`, with the API running on `http://localhost:5000` (configurable via `.env`).

Once running, CloudLens will:
1. Authenticate using the provided read-only credentials
2. Enumerate enabled regions on the target account
3. Query each supported service (EC2, S3, IAM, CloudTrail, RDS, Lambda, KMS, Config, GuardDuty) per region
4. Render results in the region-wise dashboard for review

---

## 🗺️ Roadmap

- [ ] Export findings to JSON / CSV / HTML report
- [ ] Support for additional services (VPC, ECS, EKS, API Gateway)
- [ ] Findings tagging and severity scoring
- [ ] Multi-account / cross-account scan support
- [ ] Azure and GCP visibility modules

---

## 🤝 Contributing

Contributions are welcome. Please open an issue to discuss significant changes before submitting a pull request.

1. Fork the repo
2. Create a feature branch (`git checkout -b feature/my-feature`)
3. Commit your changes
4. Push to your branch and open a PR

---

## 📄 License

This project is licensed under the [MIT License](LICENSE) — see the LICENSE file for details.

---

Acknowledgements

- [ScoutSuite](https://github.com/nccgroup/ScoutSuite) by NCC Group
- [Prowler](https://github.com/prowler-cloud/prowler)
- [CloudSploit](https://github.com/aquasecurity/cloudsploit)

