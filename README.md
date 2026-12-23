
from __future__ import annotations

from dataclasses import dataclass
from pathlib import Path
from textwrap import dedent
from typing import Iterable


# ============================================================
# PROJECT CONFIGURATION
# ============================================================

@dataclass(frozen=True)
class Profile:
    name: str = "Osama Altuhaif"
    username: str = "OsamaAltuhaif"
    email: str = "TuhaifSoft@gmail.com"
    location: str = "Yemen"

    github: str = "https://github.com/OsamaAltuhaif"
    linkedin: str = (
        "https://www.linkedin.com/in/osama-altuhaif"
    )

    output: str = "README.md"


PROFILE = Profile()

THEME = {
    "background": "090D16",
    "primary": "00D8FF",
    "secondary": "0F2942",
    "text": "FFFFFF",
    "accent": "38BDF8",
}

BADGE_STYLE = "for-the-badge"


# ============================================================
# TECHNOLOGY DATA
# ============================================================

TECHNOLOGIES = {
    "Mobile Engineering": [
        ("Flutter", "02569B", "flutter"),
        ("Dart", "0175C2", "dart"),
        ("Java", "E76F00", "openjdk"),
    ],

    "Backend Engineering": [
        ("C#", "68217A", "csharp"),
        ("ASP.NET Core", "512BD4", "dotnet"),
        ("Python", "3776AB", "python"),
    ],

    "Frontend Engineering": [
        ("JavaScript", "F7DF1E", "javascript"),
        ("HTML5", "E34F26", "html5"),
        ("CSS3", "1572B6", "css3"),
    ],

    "Database Engineering": [
        ("PostgreSQL", "4169E1", "postgresql"),
        ("SQL Server", "CC2927", "microsoftsqlserver"),
        ("MongoDB", "47A248", "mongodb"),
        ("Firebase", "FFCA28", "firebase"),
    ],
}


DATABASES = [
    {
        "name": "PostgreSQL",
        "category": "Relational Database",
        "strength": "ACID, JSONB, indexing and concurrency",
        "use": "Transactional systems and scalable APIs",
    },
    {
        "name": "SQL Server",
        "category": "Enterprise RDBMS",
        "strength": "T-SQL, enterprise tooling and integration",
        "use": "Business applications and enterprise systems",
    },
    {
        "name": "MongoDB",
        "category": "Document Database",
        "strength": "Flexible schemas and aggregation pipelines",
        "use": "Document-oriented and flexible data workloads",
    },
]


ENGINEERING_PRINCIPLES = [
    "Requirements analysis and system decomposition",
    "Domain modeling and entity relationships",
    "Separation of concerns and modular architecture",
    "REST API design and contract consistency",
    "Authentication and authorization boundaries",
    "Database normalization and indexing strategies",
    "Asynchronous programming and concurrency",
    "Input validation and centralized error handling",
    "Testing, debugging and performance optimization",
    "Documentation and maintainable delivery",
]


# ============================================================
# MARKDOWN UTILITIES
# ============================================================

class MarkdownBuilder:

    def __init__(self):
        self.sections: list[str] = []

    def add(self, content: str = "") -> None:
        self.sections.append(content.strip("\n"))

    def heading(self, title: str, level: int = 2) -> None:
        self.add(f'{"#" * level} {title}')

    def divider(self) -> None:
        self.add("---")

    def code(self, content: str, language: str) -> None:
        self.add(
            f"```{language}\n{dedent(content).strip()}\n```"
        )

    def build(self) -> str:
        return "\n\n".join(
            section for section in self.sections if section
        ) + "\n"


# ============================================================
# BADGE GENERATOR
# ============================================================

def create_badge(
    name: str,
    color: str,
    logo: str,
) -> str:

    label = name.replace(" ", "%20")

    return (
        f"![{name}]"
        f"(https://img.shields.io/badge/"
        f"{label}-{color}?style={BADGE_STYLE}"
        f"&logo={logo}&logoColor=white)"
    )


def create_technology_section() -> str:

    output = []

    for category, technologies in TECHNOLOGIES.items():

        output.append(f"### {category}")

        badges = [
            create_badge(name, color, logo)
            for name, color, logo in technologies
        ]

        output.append(" ".join(badges))

    return "\n\n".join(output)


# ============================================================
# HEADER SECTION
# ============================================================

def build_header() -> str:

    return dedent(f"""
    <div align="center">

    <!-- ENGINEERING PROFILE HEADER -->

    <img
      src="https://capsule-render.vercel.app/api?type=waving&color=0:090D16,45:0F2942,100:00D8FF&height=220&section=header&text=OSAMA%20ALTUHAIF&fontSize=48&fontColor=FFFFFF&fontAlignY=38&desc=SOFTWARE%20ENGINEERING%20%7C%20MOBILE%20%7C%20BACKEND%20%7C%20DATABASES&descAlignY=62&descSize=15"
      width="100%"
      alt="Osama Altuhaif Engineering Profile"
    />

    <a href="{PROFILE.github}">
      <img
        src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=18&duration=3000&pause=900&color=00D8FF&center=true&vCenter=true&width=850&height=55&lines=Cross-Platform+Mobile+Development;Backend+Engineering+with+ASP.NET+Core;Relational+and+NoSQL+Database+Engineering;Full-Stack+Software+Development"
        alt="Engineering Specializations"
      />
    </a>

    <p>
      <a href="{PROFILE.linkedin}">
        <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/>
      </a>
      <a href="{PROFILE.github}">
        <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white"/>
      </a>
      <a href="mailto:{PROFILE.email}">
        <img src="https://img.shields.io/badge/Email-Contact-D14836?style=for-the-badge&logo=gmail&logoColor=white"/>
      </a>
    </p>

    </div>
    """).strip()


# ============================================================
# ABOUT SECTION
# ============================================================

def build_about() -> str:

    return dedent("""
    ## ⚡ Engineering Profile

    I am a software engineer focused on designing and developing
    maintainable software systems across mobile, backend, web,
    and database technologies.

    My engineering interests include:

    - Cross-platform mobile application development.
    - Backend architecture and RESTful API engineering.
    - Relational and NoSQL database design.
    - Full-stack application development.
    - Software architecture and clean code principles.

    My approach emphasizes maintainability, scalability,
    reliability, and practical engineering solutions.
    """).strip()


# ============================================================
# ARCHITECTURE SECTION
# ============================================================

def build_architecture() -> str:

    architecture = r"""
    ┌──────────────────────────────────────────────────────────────┐
    │                 APPLICATION ECOSYSTEM                        │
    └──────────────────────────────┬───────────────────────────────┘
                                   │
              ┌────────────────────┼────────────────────┐
              │                    │                    │
              ▼                    ▼                    ▼
    ┌──────────────────┐  ┌──────────────────┐  ┌──────────────────┐
    │ CLIENT LAYER     │  │ SERVICE LAYER    │  │ DATA LAYER       │
    ├──────────────────┤  ├──────────────────┤  ├──────────────────┤
    │ Flutter / Dart   │  │ ASP.NET Core     │  │ PostgreSQL       │
    │ Java             │  │ C#               │  │ SQL Server       │
    │ HTML / CSS / JS  │  │ REST APIs        │  │ MongoDB          │
    └────────┬─────────┘  └────────┬─────────┘  └────────┬─────────┘
             │                     │                     │
             └─────────────────────┼─────────────────────┘
                                   │
                         ┌─────────▼─────────┐
                         │ INTEGRATION LAYER │
                         ├───────────────────┤
                         │ HTTPS / JSON      │
                         │ Authentication    │
                         │ Data Access       │
                         │ Firebase Services │
                         └───────────────────┘
    """

    return (
        "## 🧩 System Architecture\n\n"
        "A conceptual overview of the technologies and layers "
        "used in application development.\n\n"
        f"```text\n{architecture.strip()}\n```"
    )


# ============================================================
# DATABASE SECTION
# ============================================================

def build_database_section() -> str:

    rows = [
        "| Database | Category | Strengths | Typical Workloads |",
        "|---|---|---|---|",
    ]

    for database in DATABASES:

        rows.append(
            f"| **{database['name']}** "
            f"| {database['category']} "
            f"| {database['strength']} "
            f"| {database['use']} |"
        )

    return (
        "## 🗄️ Database Engineering\n\n"
        + "\n".join(rows)
    )


# ============================================================
# ENGINEERING STANDARDS
# ============================================================

def build_engineering_standards() -> str:

    items = "\n".join(
        f"- [ ] {principle}"
        for principle in ENGINEERING_PRINCIPLES
    )

    return (
        "## 📋 Engineering Standards\n\n"
        "Core engineering practices guiding software delivery:\n\n"
        + items
    )


# ============================================================
# CODE REFERENCE SECTION
# ============================================================

def build_code_examples() -> str:

    return dedent("""
    ## 💻 Engineering Reference Implementations

    <details>
    <summary><strong>ASP.NET Core - REST API Pattern</strong></summary>

    ```csharp
    using Microsoft.AspNetCore.Mvc;

    namespace TuhaifSoft.Api.Controllers;

    [ApiController]
    [Route("api/v1/[controller]")]
    public sealed class ProjectsController : ControllerBase
    {
        private readonly IProjectService _service;

        public ProjectsController(IProjectService service)
        {
            _service = service;
        }

        [HttpGet]
        public async Task<IActionResult> GetAll(
            CancellationToken cancellationToken)
        {
            var projects = await _service.GetAllAsync(
                cancellationToken);

            return Ok(projects);
        }
    }
    ```

    </details>

    <details>
    <summary><strong>Flutter - Repository Pattern</strong></summary>

    ```dart
    class Project {
      final String id;
      final String name;

      const Project({
        required this.id,
        required this.name,
      });

      factory Project.fromJson(Map<String, dynamic> json) {
        return Project(
          id: json['id'] as String,
          name: json['name'] as String,
        );
      }
    }

    abstract interface class ProjectRepository {
      Future<List<Project>> getProjects();
    }
    ```

    </details>

    <details>
    <summary><strong>PostgreSQL - Relational Schema</strong></summary>

    ```sql
    CREATE TABLE projects (
        id UUID PRIMARY KEY,
        project_name VARCHAR(160) NOT NULL,
        created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
    );

    CREATE INDEX idx_projects_created_at
        ON projects (created_at);
    ```

    </details>
    """).strip()


# ============================================================
# GITHUB ANALYTICS
# ============================================================

def build_analytics() -> str:

    username = PROFILE.username

    return dedent(f"""
    ## 📊 GitHub Analytics

    <div align="center">

    <img
      src="https://github-readme-stats.vercel.app/api?username={username}&show_icons=true&theme=tokyonight&hide_border=true"
      height="180"
      alt="GitHub Statistics"
    />

    <img
      src="https://github-readme-stats.vercel.app/api/top-langs/?username={username}&layout=compact&theme=tokyonight&hide_border=true"
      height="180"
      alt="Top Languages"
    />

    <img
      src="https://github-readme-streak-stats.herokuapp.com/?user={username}&theme=tokyonight&hide_border=true"
      width="75%"
      alt="GitHub Contribution Streak"
    />

    </div>
    """).strip()


# ============================================================
# FOOTER
# ============================================================

def build_footer() -> str:

    return dedent(f"""
    ## 📡 Contact & Collaboration

    | Channel | Information |
    |---|---|
    | Name | {PROFILE.name} |
    | Location | {PROFILE.location} |
    | Email | [{PROFILE.email}](mailto:{PROFILE.email}) |
    | LinkedIn | [Professional Profile]({PROFILE.linkedin}) |
    | GitHub | [Repositories]({PROFILE.github}) |

    <div align="center">

    <img
      src="https://capsule-render.vercel.app/api?type=waving&color=0:00D8FF,55:0F2942,100:090D16&height=120&section=footer"
      width="100%"
      alt="Profile Footer"
    />

    </div>
    """).strip()


# ============================================================
# DOCUMENT ASSEMBLY
# ============================================================

def generate_readme() -> str:

    document = MarkdownBuilder()

    sections = [
        build_header(),
        build_about(),
        build_architecture(),
        "## 🛠️ Technology Stack\n\n"
        + create_technology_section(),
        build_database_section(),
        build_code_examples(),
        build_engineering_standards(),
        build_analytics(),
        build_footer(),
    ]

    for index, section in enumerate(sections):

        document.add(section)

        if index < len(sections) - 1:
            document.divider()

    return document.build()


# ============================================================
# VALIDATION & FILE GENERATION
# ============================================================

def validate_profile(content: str) -> None:

    required = [
        PROFILE.name,
        PROFILE.github,
        PROFILE.email,
        "Technology Stack",
        "Database Engineering",
    ]

    missing = [
        item for item in required
        if item not in content
    ]

    if missing:
        raise ValueError(
            f"README validation failed: {missing}"
        )


def main() -> None:

    content = generate_readme()

    validate_profile(content)

    output_path = Path(PROFILE.output)

    output_path.write_text(
        content,
        encoding="utf-8",
        newline="\n",
    )

    print("=" * 60)
    print("       TUHAIFSOFT | PROFILE GENERATOR")
    print("=" * 60)

    print(f"Output: {output_path.resolve()}")
    print(f"Lines: {len(content.splitlines()):,}")
    print(f"Characters: {len(content):,}")
    print(f"Size: {output_path.stat().st_size:,} bytes")

    print("=" * 60)
    print("README generated and validated successfully.")
    print("=" * 60)


if __name__ == "__main__":
    main()
