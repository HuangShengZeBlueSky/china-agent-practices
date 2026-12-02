# 从冻结备份恢复 Qwen Code 十月审计版

在本文件所在目录用 Python 3 和 Git 执行下列恢复步骤。基底需要同级旧版本目录的九卷归档；本版差异共 51 卷。全程只写临时 Git 仓库的对象与索引。原始归档遵照属性，把一个 Windows 安装文件转成 CRLF；这里按唯一已核对的路径还原 LF，并以两次整树哈希核实。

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
target = Path(tempfile.mkdtemp(prefix="qwen-source-"))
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
        if path == b"scripts/installation/install-qwen-standalone.bat":
            raw = raw.replace(b"\r\n", b"\n")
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

恢复成功后，在打印的临时目录用 `git show :packages/core/src/skills/bundled/dataviz/SKILL.md` 查看技能。目标根树为 `e80e8a6d3249cef50fd08e95afe53d7e1e388733`。只恢复版本控制的源文件，不含提交历史、安装依赖或用户数据。
