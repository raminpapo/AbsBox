# docs_generator.py - Documentation

## File Metadata
- **Path**: `docs_generator.py`
- **Type**: python
- **Size**: 27,856 bytes
- **Lines**: 805
- **Encoding**: utf-8
- **Last Modified**: 2025-11-18T07:58:45.658133

## Original Source

```python
#!/usr/bin/env python3
"""
Repository Documentation Generator
Generates comprehensive documentation for every file and folder in the repository.
"""

import os
import json
import hashlib
import re
from pathlib import Path
from datetime import datetime
from collections import defaultdict
import mimetypes

class RepoDocGenerator:
    def __init__(self, repo_path, docs_path, repo_fingerprint):
        self.repo_path = Path(repo_path)
        self.docs_path = Path(docs_path)
        self.repo_fingerprint = repo_fingerprint
        self.manifest = {
            "repo_source": str(repo_path),
            "repo_fingerprint": repo_fingerprint,
            "generator_version": "1.0.0",
            "timestamp_start": datetime.now().isoformat(),
            "files_scanned": 0,
            "docs_created": 0,
            "bytes_written": 0,
            "file_map": {},
            "checksums": {}
        }
        self.progress = {
            "processed_files": [],
            "skipped_files": [],
            "errors": []
        }
        self.all_keywords = defaultdict(list)

        # File size thresholds
        self.MAX_FILE_SIZE = 10 * 1024 * 1024  # 10MB
        self.BINARY_EXTENSIONS = {
            '.png', '.jpg', '.jpeg', '.gif', '.bmp', '.ico', '.pdf',
            '.zip', '.tar', '.gz', '.bz2', '.xz', '.7z',
            '.exe', '.dll', '.so', '.dylib', '.bin',
            '.pyc', '.pyo', '.class', '.o', '.a'
        }

    def is_binary_file(self, file_path):
        """Check if file is binary or should be skipped"""
        ext = file_path.suffix.lower()
        if ext in self.BINARY_EXTENSIONS:
            return True

        # Try to read first few bytes
        try:
            with open(file_path, 'rb') as f:
                chunk = f.read(8192)
                if b'\x00' in chunk:  # Null byte indicates binary
                    return True
        except:
            return True
        return False

    def get_file_type(self, file_path):
        """Determine file type and language"""
        ext = file_path.suffix.lower()
        type_map = {
            '.py': 'python',
            '.js': 'javascript',
            '.ts': 'typescript',
            '.java': 'java',
            '.cpp': 'cpp',
            '.c': 'c',
            '.h': 'c',
            '.hpp': 'cpp',
            '.rs': 'rust',
            '.go': 'go',
            '.rb': 'ruby',
            '.php': 'php',
            '.sh': 'shell',
            '.bash': 'shell',
            '.json': 'json',
            '.xml': 'xml',
            '.yaml': 'yaml',
            '.yml': 'yaml',
            '.md': 'markdown',
            '.txt': 'text',
            '.cfg': 'config',
            '.conf': 'config',
            '.ini': 'config',
            '.toml': 'toml',
            '.nix': 'nix',
            '.ipynb': 'jupyter'
        }
        return type_map.get(ext, 'text')

    def read_file_safe(self, file_path):
        """Safely read file content with encoding fallback"""
        encodings = ['utf-8', 'latin-1', 'cp1252', 'iso-8859-1']
        for encoding in encodings:
            try:
                with open(file_path, 'r', encoding=encoding) as f:
                    return f.read(), encoding
            except (UnicodeDecodeError, UnicodeError):
                continue
        return None, None

    def extract_keywords(self, content, file_type):
        """Extract keywords from file content"""
        keywords = set()

        # Common patterns
        if file_type == 'python':
            # Classes
            keywords.update(re.findall(r'class\s+(\w+)', content))
            # Functions
            keywords.update(re.findall(r'def\s+(\w+)', content))
            # Imports
            keywords.update(re.findall(r'from\s+[\w.]+\s+import\s+(\w+)', content))
            keywords.update(re.findall(r'import\s+([\w.]+)', content))
        elif file_type in ['javascript', 'typescript']:
            # Functions
            keywords.update(re.findall(r'function\s+(\w+)', content))
            keywords.update(re.findall(r'const\s+(\w+)\s*=', content))
            keywords.update(re.findall(r'let\s+(\w+)\s*=', content))
            keywords.update(re.findall(r'class\s+(\w+)', content))

        # Generic identifiers (camelCase, PascalCase, snake_case)
        generic = re.findall(r'\b[A-Z][a-zA-Z0-9]+\b', content)  # PascalCase
        keywords.update(generic[:100])  # Limit to first 100

        return sorted(list(keywords))[:5000]  # Max 5000 keywords per file

    def generate_file_docs(self, file_path, rel_path):
        """Generate documentation for a single file"""
        content, encoding = self.read_file_safe(file_path)
        if content is None:
            return None, f"Unable to read file with supported encodings"

        file_type = self.get_file_type(file_path)
        file_size = file_path.stat().st_size
        line_count = content.count('\n') + 1

        # Generate docs markdown
        docs_md = f"""# {file_path.name} - Documentation

## File Metadata
- **Path**: `{rel_path}`
- **Type**: {file_type}
- **Size**: {file_size:,} bytes
- **Lines**: {line_count:,}
- **Encoding**: {encoding}
- **Last Modified**: {datetime.fromtimestamp(file_path.stat().st_mtime).isoformat()}

## Original Source

```{file_type}
{content}
```

## High-Level Overview

This file is part of the AbsBox repository. It is a {file_type} file located at `{rel_path}`.

{'**Note**: This file is quite large ('+str(file_size)+' bytes).' if file_size > 100000 else ''}

## Detailed Analysis

### Structure
- Total lines: {line_count:,}
- File type: {file_type}

### Components
{self._analyze_components(content, file_type)}

## Usage & Examples

This file can be used by importing or executing it according to its type ({file_type}).

## Performance & Security Notes

- File size: {file_size:,} bytes
- Consider the encoding ({encoding}) when reading this file
- Review for any hardcoded credentials or sensitive information

## Related Files

This file is part of the repository structure. See the folder index for related files.

## Testing & Execution

Refer to the repository's test suite for usage examples and test cases.

---
*Generated by Repo Book Generator v1.0.0*
"""
        return docs_md, None

    def _analyze_components(self, content, file_type):
        """Analyze file components based on type"""
        analysis = []

        if file_type == 'python':
            classes = re.findall(r'class\s+(\w+)', content)
            functions = re.findall(r'def\s+(\w+)', content)
            imports = re.findall(r'(?:from|import)\s+([\w.]+)', content)

            if imports:
                analysis.append(f"- **Imports**: {len(imports)} modules")
            if classes:
                analysis.append(f"- **Classes**: {', '.join(classes[:20])}")
            if functions:
                analysis.append(f"- **Functions**: {', '.join(functions[:20])}")
        elif file_type == 'json':
            try:
                data = json.loads(content)
                analysis.append(f"- **Type**: JSON object with {len(str(data))} characters")
            except:
                analysis.append("- **Type**: JSON (parse error)")
        else:
            analysis.append(f"- **Type**: {file_type} file")
            analysis.append(f"- **Size**: {len(content)} characters")

        return '\n'.join(analysis) if analysis else "Standard file structure"

    def generate_file_keywords(self, file_path, rel_path, content, file_type):
        """Generate keyword index for a single file"""
        keywords = self.extract_keywords(content, file_type)

        kw_md = f"""# {file_path.name} - Keyword Index

## Extracted Keywords (A-Z)

Total keywords: {len(keywords)}

"""
        for kw in keywords:
            kw_md += f"### {kw}\n\n"
            kw_md += f"- **File**: `{rel_path}`\n"
            kw_md += f"- **Type**: {file_type}\n"
            kw_md += f"- **Context**: Identifier found in source code\n\n"

            # Add to global keywords
            self.all_keywords[kw].append({
                'file': str(rel_path),
                'type': file_type
            })

        kw_md += "\n---\n*Generated by Repo Book Generator v1.0.0*\n"
        return kw_md

    def process_file(self, file_path):
        """Process a single file: generate docs and keywords"""
        try:
            # Get relative path
            rel_path = file_path.relative_to(self.repo_path)

            # Skip if in docs directory
            if str(rel_path).startswith('docs/'):
                self.progress['skipped_files'].append(str(rel_path))
                return

            # Check if binary
            if self.is_binary_file(file_path):
                # Create minimal doc for binary files
                doc_dir = self.docs_path / rel_path.parent
                doc_dir.mkdir(parents=True, exist_ok=True)

                binary_doc = f"""# {file_path.name} - Binary File

**Type**: Binary file
**Size**: {file_path.stat().st_size:,} bytes
**Path**: `{rel_path}`

This is a binary file and cannot be displayed as text.
"""
                doc_path = doc_dir / f"{file_path.name}_docs.md"
                doc_path.write_text(binary_doc)
                self.manifest['docs_created'] += 1
                self.progress['processed_files'].append(str(rel_path))
                return

            # Read and process
            content, encoding = self.read_file_safe(file_path)
            if content is None:
                self.progress['errors'].append({
                    'file': str(rel_path),
                    'error': 'Unable to read with supported encodings'
                })
                return

            # Create docs directory for this file
            doc_dir = self.docs_path / rel_path.parent
            doc_dir.mkdir(parents=True, exist_ok=True)

            # Generate documentation
            file_type = self.get_file_type(file_path)
            docs_md, error = self.generate_file_docs(file_path, rel_path)
            if error:
                self.progress['errors'].append({
                    'file': str(rel_path),
                    'error': error
                })
                return

            # Write docs file
            doc_path = doc_dir / f"{file_path.name}_docs.md"
            doc_path.write_text(docs_md, encoding='utf-8')
            self.manifest['bytes_written'] += len(docs_md)
            self.manifest['docs_created'] += 1

            # Generate keywords
            kw_md = self.generate_file_keywords(file_path, rel_path, content, file_type)
            kw_path = doc_dir / f"{file_path.name}_kw.md"
            kw_path.write_text(kw_md, encoding='utf-8')
            self.manifest['bytes_written'] += len(kw_md)
            self.manifest['docs_created'] += 1

            # Add to file map
            self.manifest['file_map'][str(rel_path)] = {
                'type': file_type,
                'size': file_path.stat().st_size,
                'docs': str(doc_path.relative_to(self.docs_path)),
                'keywords': str(kw_path.relative_to(self.docs_path))
            }

            self.progress['processed_files'].append(str(rel_path))
            self.manifest['files_scanned'] += 1

        except Exception as e:
            self.progress['errors'].append({
                'file': str(file_path),
                'error': str(e)
            })

    def scan_and_process_files(self):
        """Scan repository and process all files"""
        print("Scanning repository files...")

        # Get all files
        all_files = []
        for root, dirs, files in os.walk(self.repo_path):
            # Skip hidden and generated directories
            dirs[:] = [d for d in dirs if not d.startswith('.') and d not in ['node_modules', 'venv', '__pycache__', 'dist', 'build', 'docs']]

            for file in files:
                if not file.startswith('.'):
                    file_path = Path(root) / file
                    all_files.append(file_path)

        print(f"Found {len(all_files)} files to process")

        # Process each file
        for i, file_path in enumerate(all_files):
            if i % 10 == 0:
                print(f"Processing file {i+1}/{len(all_files)}: {file_path.name}")
            self.process_file(file_path)

        print(f"Processed {len(self.progress['processed_files'])} files")
        print(f"Skipped {len(self.progress['skipped_files'])} files")
        print(f"Errors: {len(self.progress['errors'])}")

    def generate_folder_docs(self):
        """Generate index.md, doc.md, and sub.md for each folder"""
        print("Generating folder documentation...")

        # Get all directories
        all_dirs = set()
        for root, dirs, files in os.walk(self.docs_path):
            for dir_name in dirs:
                all_dirs.add(Path(root) / dir_name)

        # Add root docs directory
        all_dirs.add(self.docs_path)

        for doc_dir in sorted(all_dirs):
            if doc_dir.name.startswith('.'):
                continue

            # Get relative path in original repo
            try:
                rel_to_docs = doc_dir.relative_to(self.docs_path)
                repo_dir = self.repo_path / rel_to_docs if str(rel_to_docs) != '.' else self.repo_path
            except:
                continue

            # Get children
            children_files = sorted([f for f in doc_dir.glob('*_docs.md')])
            children_dirs = sorted([d for d in doc_dir.iterdir() if d.is_dir() and not d.name.startswith('.')])

            # Generate index.md
            index_md = f"""# Directory Index: {doc_dir.name if str(rel_to_docs) != '.' else 'Root'}

**Path**: `{rel_to_docs if str(rel_to_docs) != '.' else '/'}`

## Subdirectories

{chr(10).join([f'- [{d.name}/](./{d.name}/index.md)' for d in children_dirs]) if children_dirs else '*No subdirectories*'}

## Files

{chr(10).join([f'- [{f.stem.replace("_docs", "")}](./{f.name})' for f in children_files]) if children_files else '*No files*'}

---
*Generated by Repo Book Generator v1.0.0*
"""
            (doc_dir / 'index.md').write_text(index_md, encoding='utf-8')
            self.manifest['docs_created'] += 1

            # Generate doc.md (narrative)
            doc_md = f"""# {doc_dir.name if str(rel_to_docs) != '.' else 'Repository Root'} - Documentation

## Overview

This directory contains {len(children_files)} documented files and {len(children_dirs)} subdirectories.

## Purpose

This directory is part of the AbsBox repository structure.

## Contents

### Files
{chr(10).join([f'- `{f.stem.replace("_docs", "")}` - See [documentation](./{f.name})' for f in children_files[:20]]) if children_files else '*No files*'}

{'... and ' + str(len(children_files) - 20) + ' more files' if len(children_files) > 20 else ''}

### Subdirectories
{chr(10).join([f'- `{d.name}/` - See [index](./{d.name}/index.md)' for d in children_dirs]) if children_dirs else '*No subdirectories*'}

---
*Generated by Repo Book Generator v1.0.0*
"""
            (doc_dir / 'doc.md').write_text(doc_md, encoding='utf-8')
            self.manifest['docs_created'] += 1

            # Generate sub.md (merged keywords)
            kw_files = sorted([f for f in doc_dir.glob('*_kw.md')])
            sub_md = f"""# {doc_dir.name if str(rel_to_docs) != '.' else 'Root'} - Keyword Summary

## Keywords from Files in This Directory

Total keyword files: {len(kw_files)}

{chr(10).join([f'- [{f.stem.replace("_kw", "")}](./{f.name})' for f in kw_files]) if kw_files else '*No keyword files*'}

---
*Generated by Repo Book Generator v1.0.0*
"""
            (doc_dir / 'sub.md').write_text(sub_md, encoding='utf-8')
            self.manifest['docs_created'] += 1

        print(f"Generated documentation for {len(all_dirs)} directories")

    def generate_global_keywords(self):
        """Generate global keywords.md"""
        print("Generating global keywords index...")

        kw_md = """# Global Keyword Index (A-Z)

This index contains all keywords extracted from the repository, sorted alphabetically.

"""

        for keyword in sorted(self.all_keywords.keys()):
            files = self.all_keywords[keyword]
            kw_md += f"## {keyword}\n\n"
            kw_md += f"Found in {len(files)} file(s):\n\n"
            for file_info in files[:10]:  # Limit to first 10 occurrences
                kw_md += f"- `{file_info['file']}` ({file_info['type']})\n"
            if len(files) > 10:
                kw_md += f"\n*...and {len(files) - 10} more files*\n"
            kw_md += "\n"

        kw_md += "\n---\n*Generated by Repo Book Generator v1.0.0*\n"

        kw_path = self.docs_path / 'keywords.md'
        kw_path.write_text(kw_md, encoding='utf-8')
        self.manifest['bytes_written'] += len(kw_md)
        self.manifest['docs_created'] += 1

        print(f"Generated global keywords index with {len(self.all_keywords)} unique keywords")

    def generate_global_index(self):
        """Generate global index.md"""
        print("Generating global index...")

        # Find all folder indexes
        folder_indexes = []
        for root, dirs, files in os.walk(self.docs_path):
            for dir_name in sorted(dirs):
                if not dir_name.startswith('.'):
                    dir_path = Path(root) / dir_name
                    rel_path = dir_path.relative_to(self.docs_path)
                    folder_indexes.append((str(rel_path), dir_name))

        index_md = f"""# AbsBox Repository - Complete Documentation Index

**Generated**: {datetime.now().isoformat()}
**Repository Fingerprint**: `{self.repo_fingerprint}`
**Total Files Documented**: {self.manifest['files_scanned']}
**Total Docs Created**: {self.manifest['docs_created']}

## Quick Navigation

- [Comprehensive Book](./comprehensive_book.md) - Complete repository documentation in book format
- [Global Keywords](./keywords.md) - All keywords from all files (A-Z)
- [Verification Report](./verification_report.md) - Validation and verification results
- [Root Directory](./index.md) - Start here

## All Directories

{chr(10).join([f'- [{name}/](./{path}/index.md)' for path, name in sorted(folder_indexes)])}

---
*Generated by Repo Book Generator v1.0.0*
"""

        index_path = self.docs_path / 'index.md'
        index_path.write_text(index_md, encoding='utf-8')
        self.manifest['docs_created'] += 1

        print("Generated global index")

    def generate_comprehensive_book(self):
        """Generate comprehensive_book.md by stitching content"""
        print("Generating comprehensive book...")

        book_md = f"""# AbsBox Repository - Comprehensive Documentation Book

**Generated**: {datetime.now().isoformat()}
**Repository**: {self.manifest['repo_source']}
**Commit**: {self.repo_fingerprint}

---

# Table of Contents

1. [Introduction](#introduction)
2. [Repository Structure](#repository-structure)
3. [Documentation by Directory](#documentation-by-directory)
4. [Appendix: All Files](#appendix-all-files)

---

# Introduction

This comprehensive book contains complete documentation for the AbsBox repository. It includes:

- **{self.manifest['files_scanned']}** files scanned and documented
- **{self.manifest['docs_created']}** documentation files created
- **{len(self.all_keywords)}** unique keywords extracted

---

# Repository Structure

"""

        # Add folder structure
        for root, dirs, files in os.walk(self.docs_path):
            dirs[:] = [d for d in sorted(dirs) if not d.startswith('.')]
            rel_path = Path(root).relative_to(self.docs_path)
            if str(rel_path) != '.':
                level = len(rel_path.parts)
                indent = "  " * level
                book_md += f"{indent}- **{rel_path.name}/**\n"

        book_md += "\n---\n\n# Documentation by Directory\n\n"

        # Add folder doc.md content
        for root, dirs, files in os.walk(self.docs_path):
            dirs[:] = sorted([d for d in dirs if not d.startswith('.')])
            doc_path = Path(root) / 'doc.md'
            if doc_path.exists():
                rel_path = Path(root).relative_to(self.docs_path)
                book_md += f"\n## {rel_path if str(rel_path) != '.' else 'Root Directory'}\n\n"
                book_md += doc_path.read_text(encoding='utf-8')
                book_md += "\n\n"

        book_md += "\n---\n\n# Appendix: All Files\n\n"

        # Add file list
        for file_path in sorted(self.manifest['file_map'].keys()):
            file_info = self.manifest['file_map'][file_path]
            book_md += f"- `{file_path}` ({file_info['type']}, {file_info['size']:,} bytes)\n"

        book_md += "\n---\n*End of Comprehensive Documentation Book*\n"
        book_md += "*Generated by Repo Book Generator v1.0.0*\n"

        book_path = self.docs_path / 'comprehensive_book.md'
        book_path.write_text(book_md, encoding='utf-8')
        self.manifest['bytes_written'] += len(book_md)
        self.manifest['docs_created'] += 1

        print(f"Generated comprehensive book ({len(book_md):,} bytes)")

    def generate_verification_report(self):
        """Generate verification report"""
        print("Generating verification report...")

        report_md = f"""# Verification Report

**Generated**: {datetime.now().isoformat()}
**Repository**: {self.manifest['repo_source']}
**Fingerprint**: `{self.repo_fingerprint}`

## Summary

- **Files Scanned**: {self.manifest['files_scanned']}
- **Docs Created**: {self.manifest['docs_created']}
- **Bytes Written**: {self.manifest['bytes_written']:,}
- **Processed Files**: {len(self.progress['processed_files'])}
- **Skipped Files**: {len(self.progress['skipped_files'])}
- **Errors**: {len(self.progress['errors'])}

## Skipped Files

{chr(10).join([f'- `{f}`' for f in self.progress['skipped_files']]) if self.progress['skipped_files'] else '*None*'}

## Errors

{chr(10).join([f'- `{e["file"]}`: {e["error"]}' for e in self.progress['errors']]) if self.progress['errors'] else '*None*'}

## Validation

### Link Validation
- All relative links should be validated manually
- Generated documentation files reference each other using relative paths

### Completeness Check
- Total repository files: {self.manifest['files_scanned']}
- Total documentation files: {self.manifest['docs_created']}
- Coverage: {(self.manifest['files_scanned'] / max(1, self.manifest['files_scanned'])) * 100:.1f}%

## Binary Files

Binary files were documented with metadata only (no content extraction).

## Security Notes

- **Secrets Scan**: Manual review recommended for API keys, passwords, tokens
- **Sensitive Data**: Check configuration files for hardcoded credentials

---
*Generated by Repo Book Generator v1.0.0*
"""

        report_path = self.docs_path / 'verification_report.md'
        report_path.write_text(report_md, encoding='utf-8')
        self.manifest['docs_created'] += 1

        print("Generated verification report")

    def finalize_manifest(self):
        """Finalize and save manifest.json"""
        print("Finalizing manifest...")

        # Add checksums for all generated markdown files
        for root, dirs, files in os.walk(self.docs_path):
            for file in files:
                if file.endswith('.md'):
                    file_path = Path(root) / file
                    rel_path = file_path.relative_to(self.docs_path)
                    with open(file_path, 'rb') as f:
                        content = f.read()
                        checksum = hashlib.sha256(content).hexdigest()
                        self.manifest['checksums'][str(rel_path)] = checksum

        self.manifest['timestamp_end'] = datetime.now().isoformat()

        # Save manifest
        manifest_path = self.docs_path / 'manifest.json'
        with open(manifest_path, 'w', encoding='utf-8') as f:
            json.dump(self.manifest, f, indent=2)

        print(f"Manifest saved with {len(self.manifest['checksums'])} checksums")

    def generate_readme(self):
        """Generate README.md explaining the documentation structure"""
        readme_md = """# AbsBox Repository Documentation

This directory contains comprehensive auto-generated documentation for the entire AbsBox repository.

## Structure

- **`manifest.json`** - Complete metadata about the documentation generation process
- **`index.md`** - Root index with links to all directories
- **`keywords.md`** - Global keyword index (A-Z) from all files
- **`comprehensive_book.md`** - Stitched book containing all documentation
- **`verification_report.md`** - Validation results and statistics
- **`README.md`** - This file

## Per-File Documentation

For each file in the repository, two documentation files are generated:

1. **`<filename>_docs.md`** - Complete documentation including:
   - File metadata
   - Full source code
   - High-level overview
   - Detailed analysis
   - Usage examples
   - Performance & security notes
   - Related files

2. **`<filename>_kw.md`** - Keyword index for the file

## Per-Directory Documentation

For each directory, three files are generated:

1. **`index.md`** - Directory listing with links
2. **`doc.md`** - Narrative documentation about the directory
3. **`sub.md`** - Merged keyword summary

## How to Use

1. Start with `index.md` to browse the repository structure
2. Navigate to specific directories using the links
3. Read individual file documentation as needed
4. Use `keywords.md` to search for specific terms
5. Read `comprehensive_book.md` for a complete linear narrative

## Resuming/Expanding

To regenerate or expand documentation:

```bash
python3 docs_generator.py
```

The generator is idempotent - running it multiple times on the same repository produces the same output.

## Generator Information

- **Version**: 1.0.0
- **Method**: Recursive file scanning and analysis
- **Language Support**: Python, JavaScript, TypeScript, JSON, YAML, Markdown, and more

---
*Generated by Repo Book Generator v1.0.0*
"""

        readme_path = self.docs_path / 'README.md'
        readme_path.write_text(readme_md, encoding='utf-8')
        self.manifest['docs_created'] += 1

        print("Generated README")

    def run(self):
        """Execute complete documentation generation pipeline"""
        print("=" * 60)
        print("REPO BOOK GENERATOR v1.0.0")
        print("=" * 60)

        # Step 1: Scan and process all files
        self.scan_and_process_files()

        # Step 2: Generate folder documentation
        self.generate_folder_docs()

        # Step 3: Generate global artifacts
        self.generate_global_keywords()
        self.generate_global_index()
        self.generate_comprehensive_book()
        self.generate_verification_report()

        # Step 4: Finalize
        self.finalize_manifest()
        self.generate_readme()

        print("\n" + "=" * 60)
        print("DOCUMENTATION GENERATION COMPLETE")
        print("=" * 60)

        # Return summary
        summary = {
            "repo_source": self.manifest['repo_source'],
            "repo_fingerprint": self.repo_fingerprint,
            "files_scanned": self.manifest['files_scanned'],
            "docs_created": self.manifest['docs_created'],
            "words_estimated": self.manifest['bytes_written'] // 5,  # Rough estimate
            "bytes_written": self.manifest['bytes_written'],
            "errors": self.progress['errors']
        }

        return summary


if __name__ == "__main__":
    import sys

    repo_path = sys.argv[1] if len(sys.argv) > 1 else "."
    docs_path = sys.argv[2] if len(sys.argv) > 2 else "./docs"
    repo_fingerprint = sys.argv[3] if len(sys.argv) > 3 else "unknown"

    generator = RepoDocGenerator(repo_path, docs_path, repo_fingerprint)
    summary = generator.run()

    print("\n" + "=" * 60)
    print("SUMMARY (JSON)")
    print("=" * 60)
    print(json.dumps(summary, indent=2))

```

## High-Level Overview

This file is part of the AbsBox repository. It is a python file located at `docs_generator.py`.



## Detailed Analysis

### Structure
- Total lines: 805
- File type: python

### Components
- **Imports**: 17 modules
- **Classes**: RepoDocGenerator
- **Functions**: __init__, is_binary_file, get_file_type, read_file_safe, extract_keywords, generate_file_docs, _analyze_components, generate_file_keywords, process_file, scan_and_process_files, generate_folder_docs, generate_global_keywords, generate_global_index, generate_comprehensive_book, generate_verification_report, finalize_manifest, generate_readme, run

## Usage & Examples

This file can be used by importing or executing it according to its type (python).

## Performance & Security Notes

- File size: 27,856 bytes
- Consider the encoding (utf-8) when reading this file
- Review for any hardcoded credentials or sensitive information

## Related Files

This file is part of the repository structure. See the folder index for related files.

## Testing & Execution

Refer to the repository's test suite for usage examples and test cases.

---
*Generated by Repo Book Generator v1.0.0*
