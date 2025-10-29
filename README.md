# nmap.starter.kit.abbiey
for strangers lurking and experimenting 
#!/usr/bin/env bash
# Simple Nmap scan wrapper with progressive profiles and short explanations
# Usage: ./scan.sh <target> [profile]
# Profiles: beginner (default), intermediate, advanced, udp, intrusive
# NOTE: Only scan authorized targets. Intrusive profile is lab-only.

set -euo pipefail

TARGET="${1:-}"
PROFILE="${2:-beginner}"
TIMESTAMP=$(date +%Y%m%d-%H%M%S)
OUTDIR="results/${TARGET//\//_}-${TIMESTAMP}"
mkdir -p "$OUTDIR"

if [[ -z "$TARGET" ]]; then
  echo "Usage: $0 <target> [profile]"
  echo "Profiles: beginner, intermediate, advanced, udp, intrusive"
  exit 2
fi

echo "Target: $TARGET"
echo "Profile: $PROFILE"
echo "Results directory: $OUTDIR"
echo "Note: Ensure you are authorized to scan this host."

run_nmap() {
  echo
  echo "Running: nmap $*"
  echo "---- scan output (start) ----"
  nmap "$@"
  echo "---- scan output (end) ----"
}

case "$PROFILE" in
  beginner)
    # Gentle, quick, and explanatory
    echo "Beginner profile: Top ports, service banners, safe scripts"
    echo "Before: Quick check to discover common services; good for a first pass."
    sudo nmap -sS -T3 --top-ports 100 -sV --script=banner -oA "${OUTDIR}/beginner" "$TARGET"
    echo "During: Look for open ports, service banners, and any oddities."
    ;;
  intermediate)
    # Broader scan, full TCP port range, version detection
    echo "Intermediate profile: Full TCP port scan and service/version detection"
    echo "Before: More comprehensive scan; takes longer but finds unusual ports."
    sudo nmap -sS -p- -T4 -sV --version-intensity 5 --script=default -oA "${OUTDIR}/intermediate" "$TARGET"
    echo "During: Monitor progress; filtered ports may indicate firewalls."
    ;;
  advanced)
    # Add host OS detection and safe NSE
    echo "Advanced profile: OS detection + safe NSE scripts"
    echo "Before: Gathers OS fingerprint and service-level details; risk low."
    sudo nmap -sS -p- -T4 -sV -O --script=default,safe -oA "${OUTDIR}/advanced" "$TARGET"
    echo "During: OS detection is probabilistic — treat results as hints, not facts."
    ;;
  udp)
    # Targeted UDP scan (slow)
    echo "UDP profile: Target common UDP ports (DNS/NTP/SNMP)."
    echo "Before: UDP is slower and less reliable — absence of response is not confirmation of closed."
    sudo nmap -sU -T4 -p 53,67,68,69,123,161 -sV --script=default -oA "${OUTDIR}/udp" "$TARGET"
    echo "During: Patience required. Consider increasing --max-retries for noisy networks."
    ;;
  intrusive)
    # Intrusive / vuln scripts — explicit lab-only warning
    echo "INTRUSIVE profile: Vulnerability scripts (lab-only)."
    echo "WARNING: This can crash services or be considered an exploit. Run only on lab targets you control."
    read -p "Type YES to continue with intrusive scan: " CONFIRM || true
    if [[ "$CONFIRM" != "YES" ]]; then
      echo "Intrusive scan aborted."
      exit 0
    fi
    sudo nmap -sS -p- -T4 -sV --script=vuln -oA "${OUTDIR}/intrusive" "$TARGET"
    echo "During: Watch the target for service restarts and network instability."
    ;;
  *)
    echo "Unknown profile: $PROFILE"
    echo "Available profiles: beginner, intermediate, advanced, udp, intrusive"
    exit 2
    ;;
esac

echo "Scan complete. Results saved to $OUTDIR"
