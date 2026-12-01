# 从私库离线恢复 2026-10-24 的 LobsterAI 源码树

在本文件所在目录启动 Python 3（需要 Git）。以下示例从两个版本的清单读取分卷，校验原始字节，以空的 Git 对象库重建文件与模式，再应用差异。它会创建一个新的临时目录并打印路径与根树标识。只操作数据和 Git 索引，不需要上游程序、模型或网络。基底的七卷与目标目录的 91 个差异分卷都要下载到位。

```python
# 从当前目录的清单恢复完整源码树，保留可执行位、符号链接和原始字节。
import gzip
import hashlib
import io
import json
import subprocess
import tarfile
import tempfile
from pathlib import Path

def join_checked(directory, parts, expected):
    """输入分卷目录、清单和总哈希；逐卷校验并合并，输出归档字节。"""
    data = bytearray()
    for part in parts:
        fragment = (directory / part["path"]).read_bytes()
        if len(fragment) != part["bytes"] or hashlib.sha256(fragment).hexdigest() != part["sha256"]:
            raise ValueError(part["path"])
        data.extend(fragment)
    if hashlib.sha256(data).hexdigest() != expected:
        raise ValueError("合并后的归档校验失败")
    return bytes(data)

def git(*args, data=None):
    """输入 Git 参数和可选字节，只操作新建的临时仓库，返回命令输出。"""
    return subprocess.check_output(["git", "-C", str(target), *args], input=data)

here = Path.cwd()
manifest = json.loads((here / "manifest.json").read_text())
base_path = (here / manifest["base_manifest"]).resolve()
base = json.loads(base_path.read_text())
verified = manifest["archive_verification"]
original = join_checked(base_path.parent, base["archive_parts"], verified["base_archive_sha256"])
delta = join_checked(here, manifest["delta_parts"], verified["delta_sha256"])
target = Path(tempfile.mkdtemp(prefix="lobster-source-"))
git("init", "--quiet")
entries = bytearray()
with tarfile.open(fileobj=io.BytesIO(original), mode="r:gz") as archive:
    for member in archive:
        if member.isdir():
            continue
        if not (member.isfile() or member.issym()):
            raise ValueError(member.name)
        path = member.name.split("/", 1)[1].encode()
        if member.issym():
            mode, raw = b"120000", member.linkname.encode()
        else:
            mode = b"100755" if member.mode & 0o111 else b"100644"
            raw = archive.extractfile(member).read()
        blob = git("hash-object", "-w", "--stdin", data=raw).strip()
        entries.extend(mode + b" " + blob + b"\t" + path + b"\0")
git("update-index", "-z", "--index-info", data=entries)
if git("write-tree").decode().strip() != verified["base_root_tree"]:
    raise ValueError("冻结基底的目录树不一致")
git("apply", "--cached", "--binary", "--whitespace=nowarn", "-", data=gzip.decompress(delta))
tree = git("write-tree").decode().strip()
if tree != verified["restored_root_tree"]:
    raise ValueError("审计版本的目录树不一致")
print(target, tree)
```

预期根树为 `a2b943ec01547c25b78a9dcbfdccfb70561babde`。在打印出的临时目录中，用 `git show :SKILLs/create-plan/SKILL.md` 可读原始计划技能，或用 `git ls-files --stage` 查看全部 3,487 个文件及其模式。此恢复方法重建索引和 Git 对象，工作目录保持为空。清单另列独立生成的压缩包哈希，以便区分树相同与压缩字节相同。
