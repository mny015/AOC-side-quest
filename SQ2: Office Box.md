```python
#!/usr/bin/env python3

import re
import sys
from pathlib import Path


def main():
    if len(sys.argv) != 2:
        print(f"Usage: python3 {sys.argv[0]} <video.mp4>")
        sys.exit(1)

    try:
        data = Path(sys.argv[1]).read_bytes()

        print("[*] Analyzing MP4 file...")

        # Locate the hidden ELF header
        match = re.search(
            rb"7f454c46[0-9a-f]{120}",
            data,
            re.IGNORECASE
        )

        if not match:
            sys.exit("[-] ELF header not found!")

        header = bytes.fromhex(match.group().decode())

        print("[+] Hidden ELF header found!")
        print(f"[+] Header: {header.hex()}")

        # Restore the original ELF header
        restored = header + data[len(header):]

        # Save the reconstructed binary
        output = Path("game")

        with output.open("xb") as f:
            f.write(restored)

        print("[+] ELF successfully reconstructed!")
        print(f"[+] Output: {output}")
        print(f"[+] Size: {output.stat().st_size} bytes")
        print("[+] Good luck solving the puzzle! XD")

    except (OSError, ValueError) as e:
        sys.exit(f"[-] Error: {e}")


if __name__ == "__main__":
    main()
    ```