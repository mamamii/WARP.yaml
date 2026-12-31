from pathlib import Path
import re

source = Path("README.md")
target = Path("README_整理版.md")

text = source.read_text(encoding="utf-8")

lines = text.splitlines(keepends=True)
result = []
in_code = False

for line in lines:
    stripped = line.lstrip()

    # 保留代码块内容
    if stripped.startswith("```") or stripped.startswith("~~~"):
        in_code = not in_cod~~        result.append(line)
        continue

    if not in_code:
        match = re.match(r"^(#{1,5})(~~+)(.*)$", line)

        if match*~~           hashes, space, title *~~atch.groups()
            line =*~~" * (len(hashes) + 1) + space + *~~le

    result.append(line)

tar*~~.write_text("".join(result), enc*~~ng="utf-8")

print(f"已生成：{target*~~
