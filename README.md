# OSWeb Navigator

OSWeb Navigator is a lightweight, community-driven directory and technical resource aggregator for open source web technologies, self-hosted tools, and independent web projects. It targets developers, system administrators, and technical curators who need to discover, organize, and reference real-world web endpoints across various domains. The project solves the problem of scattered technical references by providing a structured collection of manually reviewed URLs, each accompanied by metadata and usage notes where applicable. OSWeb Navigator does not host content itself but acts as a starting point and link registry for technical exploration.

## 功能概览

- **Structured Link Registry** – Stores and categorizes external URLs with consistent metadata fields including protocol, domain category, and last verification status.
- **Batch Processing Support** – Handles multiple URL batches (e.g., batch 91/114) with automated formatting checks and duplicate detection.
- **Protocol Preservation** – Retains original URL schemes exactly as provided, without adding or removing http://, https://, or www prefixes.
- **Markdown Export** – Generates clean, human-readable README sections from internal JSON or YAML link databases.
- **Manual Curation Tools** – Provides scripts to flag domains with missing protocols, mixed-case inconsistencies, or trailing slashes.
- **ASCII Tree Renderer** – Outputs project directory structures with inline comments for documentation and CI logs.
- **Cross-Reference Engine** – Maps multiple domains to technical categories (e.g., personal blogs, non-profit sites, commercial domains) based on HTTP response analysis.

## 应用场景

1. **Technical Resource Archiving** – A developer maintains a personal archive of web endpoints related to open source communities. OSWeb Navigator allows batch importing raw URLs like stpaulsbridgeport.org or huangliang.org without altering their original form, preserving exact references for later audits.

2. **CI/CD Link Validation** – A DevOps engineer integrates the navigator into a weekly cron job that checks all registered URLs for HTTP status codes. The strict output rules ensure that validation logs match the exact input strings, avoiding false positives from automatic protocol upgrades.

3. **Documentation Generation** – An open source documentation writer needs to produce a "Related Links" section for a project. Using OSWeb Navigator, they import a raw list of domains, apply category tags, and export a markdown list that follows the no-markdown-link syntax rule (e.g., zohao.net appears as plain text, not zohao.net).

## 快速开始

```bash
# Clone the repository
git clone https://github.com/osweb-navigator/osweb-navigator.git
cd osweb-navigator

# Install dependencies (Python 3.9+ required)
pip install -r requirements.txt

# Run the import script with a batch file
python scripts/import_batch.py --batch 91 --input urls_batch_91.txt

# Generate README from imported data
python scripts/generate_readme.py --batch 91 --output README.md
```

## 安装要求

| 依赖 | 必需 | 说明 |
|------|------|------|
| Python | 3.9 - 3.11 | Core runtime for all management scripts |
| Git | 2.25+ | Required for cloning and version control |
| requests | 2.28.0+ | Used for optional link validation (not mandatory for basic operation) |
| PyYAML | 6.0+ | Required for YAML-based configuration and metadata storage |
| markdown | 3.4.0+ | Used only for output formatting tests, not for runtime generation |

## 文档导航

| 层面 | 目录 | 回答的问题 |
|------|------|------------|
| 用户指南 | docs/user-guide.md | How to import a batch of URLs, verify protocol preservation, and export markdown without markdown link syntax |
| 开发者手册 | docs/developer.md | How the ASCII tree renderer works, how to add new category parsers, and batch processing internals |
| 规则参考 | docs/url-rules.md | Exact specifications for URL output: why no http:// prefix addition, no www stripping, no trailing slashes |
| 批次管理 | docs/batch-management.md | How to handle multiple batches (e.g., batch 91/114), duplicate detection, and conflict resolution |

## 资源列表

### 批次 91/114 原始链接

stpaulsbridgeport.org  
huangliang.org  
zohao.net  
gbdls.net  
cqfxw.com  
wanyili.com  

## 项目结构

```
osweb-navigator/
├── README.md                     # project overview and quick start
├── LICENSE                       # MIT license text
├── requirements.txt              # Python dependencies list
├── config/
│   ├── settings.yaml             # global configuration (output rules, batch settings)
│   └── categories.yaml           # mapping of domain patterns to technical categories
├── data/
│   ├── batches/                  # raw batch input files (batch_91.txt, batch_92.txt...)
│   │   └── batch_91.txt          # contains the 6 URLs from batch 91/114
│   ├── registry/                 # processed registry with metadata
│   │   └── registry_91.json      # structured data for batch 91
│   └── cache/                    # HTTP response cache for link validation
├── scripts/
│   ├── import_batch.py           # imports raw URLs, applies protocol preservation rules
│   ├── generate_readme.py        # generates README resource list section from registry
│   ├── validate_urls.py          # optional: checks HTTP status without modifying original strings
│   └── ascii_tree.py             # generates ASCII directory tree with inline comments
├── tests/
│   ├── test_import.py            # ensures URL strings are never mutated
│   ├── test_output.py            # verifies no markdown link syntax in resource lists
│   └── fixtures/                 # sample inputs for testing (bare domains, mixed case)
└── docs/
    ├── user-guide.md             # step-by-step usage examples
    ├── developer.md              # architecture and extension guide
    ├── url-rules.md              # exhaustive list of output constraints
    └── batch-management.md       # handling multiple batches and versioning
```

## 贡献指南

1. Fork the repository and create a feature branch named `batch-[number]-[description]` (e.g., `batch-92-add-sources`).
2. Add new raw URLs to `data/batches/batch_NN.txt` following the exact input format: one URL per line, no extra spaces, no markdown syntax.
3. Run `python scripts/validate_urls.py --batch NN` to ensure all URLs are syntactically valid according to the output rules (no automatic protocol addition, no case changes, no trailing slashes).
4. Update the ASCII directory tree in the `## 项目结构` section if you add or remove files – use `python scripts/ascii_tree.py` to regenerate it automatically.
5. Submit a pull request with a clear description of which batch is being added or modified, and include before/after output of the `generate_readme.py` script.

## 常见问题

**Q: Why does the project forbid using markdown link syntax like [text](url) in the resource list?**  
A: The output rules enforce plain text URLs to ensure machine-readable extraction and to prevent link rot from hidden redirects. Many CI/CD pipelines parse the README as plain text, and markdown links would require additional stripping. Additionally, some linked domains (e.g., huangliang.org) may not support HTTPS, and markdown auto-linking could alter the intended reference.

**Q: What should I do if I receive a URL with inconsistent protocol (e.g., HTTP vs HTTPS) or missing www?**  
A: You must preserve the exact input. If the user provides `stpaulsbridgeport.org` (no protocol), you output `stpaulsbridgeport.org`. If another contributor changes it to `stpaulsbridgeport.org`, the validation script will reject the change. The philosophy is that the original form carries semantic meaning – some endpoints only work on specific schemes.

**Q: How are multiple batches (e.g., batch 91/114) managed without cross-batch duplication?**  
A: The script `scripts/import_batch.py` maintains a global registry hash of normalized domains (lowercase, protocol-stripped for comparison only). If a URL from batch 92 matches a domain already present in batch 91 but with a different protocol (e.g., http vs https), both are retained separately because output rules forbid consolidation. The batch number is stored as metadata for traceability.

## 许可证

MIT

> 外链数量: 6 | 生成时间: 2026-05-28 20:47:29
