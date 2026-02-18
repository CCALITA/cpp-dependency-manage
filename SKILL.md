---
name: cpp-dependency-manage
description: AI skill for managing C++ dependencies with Nix. When user wants reproducible builds, declarative environments, or isolated dev shells - use Nix.
tags: [cpp, nix, dependency, build, reproducible]
triggers:
  - "nix"
  - "dependency management"
  - "reproducible build"
  - "nix-shell"
  - "flake"
  - "install c++"
  - "dev environment"
  - "cmake nix"
version: 1.0.0
source: https://github.com/NixOS/nix
upstream_version: "2.24"  # Nix stable channel
last_updated: "2026-02-18"
changelog: |
  - Initial skill for Nix C++ dependency management
author: Skill Factory
---

# C++ Dependency Manager (Nix)

**Task: Help user set up reproducible C++ development environment using Nix**

---

## Step 1: Understand the Need

Ask or infer:
1. **What packages needed?** (GCC, CMake, libraries)
2. **Single project or system-wide?**
3. **Reproducible requirement?** (yes → flakes)
4. **Platform?** (Linux/macOS)

---

## Step 2: Quick Solutions

### Install Nix

```bash
# Single-user (recommended for start)
sh <(curl -L https://nixos.org/nix/install)

# Or with flakes enabled
sh <(curl -L https://nixos.org/nix/install) --daemon --yes
```

### One-liner Package Install

```bash
# Install package temporarily
nix run nixpkgs#cmake -- cmake --version

# Install package permanently
nix profile install nixpkgs#cmake

# Search for packages
nix search nixpkgs cmake
```

---

## Step 3: Dev Shell Templates

### Template 1: Simple Shell (default.nix)

```nix
# default.nix
{ pkgs ? import <nixpkgs> {} }:

pkgs.mkShell {
  buildInputs = with pkgs; [
    cmake
    gcc
    gdb
    boost
    sqlite
  ];
}
```

**Use:** `nix-shell` enters shell with packages

### Template 2: Flake Project (flake.nix)

```nix
# flake.nix
{
  inputs.nixpkgs.url = "github:NixOS/nixpkgs/nixos-24.05";

  outputs = { self, nixpkgs }: {
    devShells.x86_64-linux.default = nixpkgs.legacyPackages.x86_64-linux.mkShell {
      buildInputs = with nixpkgs.legacyPackages.x86_64-linux; [
        cmake
        gcc13
        boost179
        sqlite
        pkg-config
      ];
    };
  };
}
```

**Use:** `nix develop` enters shell (needs flakes enabled)

### Template 3: C++ Project with CMake

```nix
# flake.nix for CMake project
{
  inputs.nixpkgs.url = "github:NixOS/nixpkgs/nixos-24.05";

  outputs = { self, nixpkgs }: {
    devShells.x86_64-linux.default = 
      nixpkgs.legacyPackages.x86_64-linux.mkShell {
        buildInputs = with nixpkgs.legacyPackages.x86_64-linux; [
          cmake
          gcc13
          boost
          eigen
        ];
        
        # Set CMake preset
        shellHook = ''
          export CMAKE_PREFIX_PATH="${boost}/:${eigen}"
        '';
    };
  };
}
```

---

## Step 4: Common Patterns

### Pattern: Search Packages

```bash
# Search
nix search nixpkgs boost

# With flakes
nix search github:NixOS/nixpkgs boost
```

### Pattern: Run Single Command

```bash
# Run cmake without installing
nix run nixpkgs#cmake -- --build .
```

### Pattern: Pin Specific Version

```nix
# Pin to specific commit
inputs.nixpkgs.url = "github:NixOS/nixpkgs/e2d72d7f0e";  # Commit hash
```

### Pattern: Multiple GCC Versions

```nix
buildInputs = with pkgs; [
  gcc12  # GCC 12
  gcc13  # GCC 13  
  llvm_16
];
```

---

## Step 5: Troubleshooting

| Issue | Fix |
|-------|-----|
| " flakes not enabled" | Add to `~/.config/nix/nix.conf`: `experimental-features = nix-command flakes` |
| "no such package" | Use correct name: `nix search nixpkgs <name>` |
| "permission denied" | Run `sudo chown -R $USER ~/.local/nix` |
| "hash mismatch" | Update flake: `nix flake update` |

---

## Step 6: Common Packages

| Package | Nix Name |
|---------|----------|
| CMake | `cmake` |
| GCC | `gcc`, `gcc13`, `gcc14` |
| Clang | `clang_17`, `llvm_17` |
| Boost | `boost179`, `boost180` |
| Eigen | `eigen` |
| OpenCV | `opencv4` |
| SQLite | `sqlite` |
| fmt | `fmt` |
| spdlog | `spdlog` |
| nlohmann_json | `nlohmann_json` |

---

## Quick Reference

```
┌─────────────────────────────────────────────┐
│           Decision Cheat Sheet                │
├─────────────────────────────────────────────┤
│ Quick try → nix run nixpkgs#<pkg>         │
│ One project → default.nix + nix-shell      │
│ Reproducible → flake.nix + nix develop     │
│ Pin version → Use commit hash in input     │
│ Multi-version → List in buildInputs        │
└─────────────────────────────────────────────┘
```

---

## Commands

- `nix search nixpkgs <pkg>` - Find package
- `nix run nixpkgs#<pkg>` - Run without install
- `nix-shell` - Enter shell (default.nix)
- `nix develop` - Enter flake shell
- `nix profile install nixpkgs#<pkg>` - Permanent install
- `nix flake update` - Update dependencies
