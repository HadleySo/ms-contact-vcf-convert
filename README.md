# Windows `.contact` to vCard Converter (VCARD 4.0)

A Python tool for converting legacy Windows Contacts (`.contact` XML files) into modern vCard (`.vcf`) files, with support for names, emails, phone numbers, addresses, dates, notes, relationships, and relationships in iOS.

---

## Overview

Includes:

- XML parsing for inspecting Windows Contact files  
- Field extraction helpers for schema variations  
- Relationship mapping, including iOS‑specific `X-ABRELATEDNAMES` support  
- Batch conversion outputs individual `.vcf` files and a combined VCF file  


## Fields

The script reads each contact file and extracts:

- Names (given, middle, family, formatted)  
- Nicknames  
- Email addresses + labels  
- Phone numbers + labels (with hyphen normalization)  
- URLs  
- Physical addresses  
- Notes  
- Birthdays, anniversaries, and other labeled dates  
- Company, department, and job title  
- Related people (spouse, child, coworker, etc.)



## Outputs

1. Place your Windows `.contact` files in a directory called `./Contact`
2. Run:

   ```python
   convert_contact_dir("./Contact", "./output")

## pythonvCard4

Based off of modified [`sharf-shawon/pythonvCard4`](https://github.com/sharf-shawon/pythonvCard4)
