# os-project
## 🖥️ Operating Systems Course Project – File System Implementation

**Instructor:** Dr. Hossein Asadi  
**Course Duration:** October 2025 – February 2026  

Also HW are available: https://drive.google.com/drive/folders/1dxGjF3XoWf2CItW20FGjd2D-NxYhm4LE

### 📌 Project Overview

In this project, we completed the development of a custom file system and integrated it into the Linux operating system using a **Linux Kernel Module (LKM)**. The implementation builds on earlier practical exercises where the file system logic was developed step by step in user space.

The final result is a functional file system with directory support, efficient addressing, and integration at the kernel level.

---

### 🎯 Objectives

- Gain hands-on experience with **Linux Kernel Modules (LKM)**
- Implement a complete file system under an LKM with supporting tools
- Design and implement efficient file addressing
- Implement **hard links** and **symbolic links**

---

### 🧩 Project Structure

#### **Part 1 – Directory & Path Support**
Enhanced the file system to support hierarchical directories and path-based addressing.

Key features:
- Added directory (`dirent`) structures
- Implemented path traversal from the root directory
- Added `cwd` (current working directory) to the CLI
- Implemented common file system commands:
  - `cd` – change directory  
  - `ls` – list directory contents  
  - `cp` – copy files  
  - `mv` – move/rename files  
- Updated `open` to support relative paths based on `cwd`

---

#### **Part 2 – File System Formatter Tool**
Developed a tool (`deadbeef.mkfs`) that prepares a memory region to be used by the file system, making it ready for use by the CLI or the kernel module.

---

#### **Part 3 – Kernel Module File System**
Integrated the file system into Linux as a full kernel-level file system via **LKM**.

Core features:
- Bitmask-based free list management
- Support for variable-length files
- Full directory support
- *(Bonus)* Multi-user access using locking mechanisms  
- *(Bonus)* Linux-style permissions and ownership support  

---

### ⭐ Bonus Optimization

Improved file block addressing from **O(n)** (linked-list traversal) to **O(log n)** using a more efficient indexing structure.

---

### 📄 Deliverables

The project submission includes:

- Complete source code  
- Documentation for building and running the project  
- Required software dependencies  
- Technical analysis of the implementation  
- Final report including:
  - Code explanations  
  - Results  
  - Performance analysis  
  - Implementation challenges  

---
