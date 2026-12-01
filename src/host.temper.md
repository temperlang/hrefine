# Hosts

The URL Standard's [hosts](https://url.spec.whatwg.org/#hosts-(domains-and-ip-addresses))
section: a URL's host is a domain, an IPv4 address, an IPv6 address, an
opaque host (for URLs that aren't special, such as `foo://host`), or
empty. Each kind parses differently, and serializes to a string. The
parser returns the host serialized, as the URL's getters give it:
`example.com`, `127.0.0.1`, `[::1]`, since the kind can be read from
that again, which is rarely needed.

## Checking a Host

Parses `input` as a special URL's host, as in `https://input/`, with
the standard's [host parser](https://url.spec.whatwg.org/#concept-host-parser):
a domain, converted to ASCII and checked, or an IPv4 address in any of
its forms, or an IPv6 address in brackets. It throws `InvalidHost` where the host
parser fails, as on a space or other forbidden code point, a bad
international domain name, an IPv4 address out of range, or nothing at
all. Unlike `domainToAscii`, it checks a host, so use it for that.

    export let parseHost(input: String): Host throws InvalidHost {
      Host.parse(input) ?? throw new InvalidHost()
    }

A parsed host: what kind it is, and its
[serialization](https://url.spec.whatwg.org/#concept-host-serializer),
as a URL's `hostname` gives it, which `toString` gives too. The
constructor is private, so every `Host` is a parsed one: `Host.parse`
is the same as `parseHost`, but gives null where that throws.

    export class Host {
      public kind: HostKind;
      public serialized: String;

      private constructor(kind: HostKind, serialized: String) {
        this.kind = kind;
        this.serialized = serialized;
      }

      public static parse(input: String): Host? {
        let serialized = runHostParser(input, false, null, 0);
        if (serialized == null) { null } else { new Host(kindOfHost(serialized, true), serialized) }
      }

      public toString(): String { serialized }
    }

The kinds of host, each with its name, which `toString` gives too:
`domain`, `ipv4`, `ipv6`, `opaque` (in URLs that aren't special), and
`empty`.

    export class HostKind {
      public name: String;

      private constructor(name: String) {
        this.name = name;
      }

      public toString(): String { name }

      @operator("==")
      public eq(other: HostKind): Boolean { name == other.name }

      public static domain = new HostKind("domain");
      public static ipv4 = new HostKind("ipv4");
      public static ipv6 = new HostKind("ipv6");
      public static opaque = new HostKind("opaque");
      public static empty = new HostKind("empty");
    }

The kind of a serialized host, in a URL that's `special` or not. A
special URL's domain can't end in a number, which would have made it an
IPv4 address, so a last label of digits means one.

    let kindOfHost(host: String, special: Boolean): HostKind {
      if (host.isEmpty) {
        HostKind.empty
      } else if (host[String.begin] == char'[') {
        HostKind.ipv6
      } else if (!special) {
        HostKind.opaque
      } else if (isDigit(host[host.prev(host.end)])) {
        if (lastLabelIsDigits(host)) { HostKind.ipv4 } else { HostKind.domain }
      } else {
        HostKind.domain
      }
    }

    let lastLabelIsDigits(host: String): Boolean {
      var digits = true;
      var i = host.end;
      while (digits && i > String.begin && host[host.prev(i)] != char'.') {
        i = host.prev(i);
        digits = isDigit(host[i]);
      }
      digits
    }

## Host Parsing

The [host parser](https://url.spec.whatwg.org/#concept-host-parser)
takes the text between the `//` and the path, minus any user, password,
and port, and whether it's opaque (the URL isn't special). Bracketed
input is an IPv6 address; opaque input is an opaque host; anything else
is a domain, after percent-decoding, unless it ends in a number, as
`127.0.0.1` and `0x7f.1` do, which makes it an IPv4 address. It notes
validation errors in `log`, if given, at `at`, where the host starts.

    let runHostParser(input: String, isOpaque: Boolean, log: ErrorLog?, at: Int): String? {
      if (input.hasIndex(String.begin) && input[String.begin] == char'[') {
        let last = input.prev(input.end);
        if (input[last] != char']' || last == String.begin) {
          noteAt(log, "IPv6-unclosed", at);
          return null;
        }
        "[${serializeIpv6(parseIpv6(input.slice(input.next(String.begin), last), log, at) ?? return null)}]"
      } else if (isOpaque) {
        parseOpaqueHost(input, log, at)
      } else {
        let host = parseDomain(input, log, at) ?? return null;
        if (log != null) {
          noteHostForm(log, input, host, at);
        }
        host
      }
    }

Strict mode's own two errors, for hosts the standard reads without a
validation error, but cautious parsers refuse or read otherwise: an
IPv4 address written any way but as its serialization, as `127.1`,
`0x7f.1`, `2130706433`, or full-width digits (`0x7f.1` and a trailing
dot are the standard's errors too), and a domain with escapes in it, as
`%65vil.example`.

(The domain comes first: Temper's C# backend writes an `if` holding
only an `if` without braces, so a following `else` would bind to the
inner one.)

    let noteHostForm(log: ErrorLog, input: String, host: String, at: Int): Void {
      if (kindOfHost(host, true) != HostKind.ipv4) {
        var escaped = false;
        for (var i = String.begin; !escaped && input.hasIndex(i); i = input.next(i)) {
          escaped = input[i] == char'%';
        }
        if (escaped) {
          noteStrict(log, "domain-percent-encoded", at);
        }
      } else if (input != host) {
        noteStrict(log, "IPv4-non-canonical", at);
      }
    }

Otherwise it's a domain: the input percent-decoded, then decoded as
UTF-8 (without dropping a byte order mark, which IDNA ignores anyway),
then [converted to ASCII](idna.temper.md), which maps and checks
international domain names. The result can't hold a [forbidden domain
code point](#forbidden-code-points).

Most hosts are ASCII without `%`, which decoding doesn't change, and
which converting only lowercases, so one look at each code point
checks for all that, and for forbidden ones.

    let parseDomain(input: String, log: ErrorLog?, at: Int): String? {
      var plain = true;
      var upper = false;
      var forbidden = false;
      for (var i = String.begin; plain && input.hasIndex(i); i = input.next(i)) {
        let c = input[i];
        if (c >= 0x80 || c == char'%') {
          plain = false;
        } else if (c >= char'A' && c <= char'Z') {
          upper = true;
        } else if (isForbiddenDomainCode(c)) {
          forbidden = true;
        }
      }
      if (plain && (forbidden || input.isEmpty)) {
        noteAt(log, if (forbidden) { "domain-invalid-code-point" } else { "domain-to-ASCII" }, at);
        return null;
      }
      let asciiDomain = if (!plain) {
        let decoded = utf8Decode(percentDecode(input));
        if (log == null) {
          domainToAscii(decoded) ?? return null
        } else {
          domainToAsciiNoting(decoded, log, at) ?? return null
        }
      } else if (upper) {
        asciiLowercase(input)
      } else {
        input
      };
      if (!plain) {
        for (var i = String.begin; asciiDomain.hasIndex(i); i = asciiDomain.next(i)) {
          if (isForbiddenDomainCode(asciiDomain[i])) {
            noteAt(log, "domain-invalid-code-point", at);
            return null;
          }
        }
      }
      if (endsInANumber(asciiDomain)) {
        serializeIpv4(parseIpv4(asciiDomain, log, at) ?? return null)
      } else {
        asciiDomain
      }
    }

Domain to ASCII, noting where it fails, for a log.

    let domainToAsciiNoting(domain: String, log: ErrorLog?, at: Int): String? {
      let ascii = domainToAscii(domain);
      if (ascii == null) {
        noteAt(log, "domain-to-ASCII", at);
        null
      } else {
        ascii
      }
    }

## Forbidden Code Points

A [forbidden host code
point](https://url.spec.whatwg.org/#forbidden-host-code-point) can't be
in any host: U+0000, tab, newline, carriage return, space, `#`, `/`,
`:`, `<`, `>`, `?`, `@`, `[`, `\`, `]`, `^`, and `|`.

    let isForbiddenHostCode(c: Int): Boolean {
      c == 0 || c == 0x9 || c == 0xA || c == 0xD || c == char' ' || c == char'#' ||
        c == char'/' || c == char':' || c == char'<' || c == char'>' || c == char'?' ||
        c == char'@' || c == char'[' || c == 0x5C || c == char']' || c == char'^' ||
        c == char'|'
    }

A [forbidden domain code
point](https://url.spec.whatwg.org/#forbidden-domain-code-point) can't
be in a domain: those, any C0 control, `%`, and U+007F.

    let isForbiddenDomainCode(c: Int): Boolean {
      isForbiddenHostCode(c) || c <= 0x1F || c == char'%' || c == 0x7F
    }

## Opaque Hosts

The [opaque-host parser](https://url.spec.whatwg.org/#concept-opaque-host-parser)
fails on a forbidden host code point, and otherwise escapes controls and
code points past ASCII, with the C0 control percent-encode set. Code
points that aren't URL code points are errors, but not failures.

    let parseOpaqueHost(input: String, log: ErrorLog?, at: Int): String? {
      for (var i = String.begin; input.hasIndex(i); i = input.next(i)) {
        if (isForbiddenHostCode(input[i])) {
          noteAt(log, "host-invalid-code-point", at);
          return null;
        }
      }
      if (log != null) {
        var k = at;
        for (var i = String.begin; input.hasIndex(i); i = input.next(i)) {
          noteUnit(log, input, i, k);
          k += 1;
        }
      }
      percentEncodeString(input, c0ControlSet)
    }

## IPv4

A domain [ends in a number](https://url.spec.whatwg.org/#ends-in-a-number-checker)
if its last label, ignoring one trailing dot, is all decimal digits or
parses as an IPv4 number, as `0x7f` does. Then it must be an IPv4
address, or it fails: `1.2.3.09` fails, since `09` is a bad octal
number.

    let endsInANumber(input: String): Boolean {
      if (!lastLabelStartsWithDigit(input)) {
        false
      } else {
        let parts = input.split(".").toListBuilder();
        if (parts[parts.length - 1] == "" && parts.length > 1) {
          parts.removeLast();
        }
        let last = parts[parts.length - 1];
        (last != "" && allDigits(last)) || ipv4NumberOrNegative(last) >= 0i64
      }
    }

Every IPv4 number starts with a digit, so a last label that doesn't
can't be one, which is quick to see, as with most domains.

    let lastLabelStartsWithDigit(input: String): Boolean {
      var end = input.end;
      if (end > String.begin && input[input.prev(end)] == char'.') {
        end = input.prev(end);
      }
      var start = end;
      while (start > String.begin && input[input.prev(start)] != char'.') {
        start = input.prev(start);
      }
      start < end && isDigit(input[start])
    }

    let allDigits(s: String): Boolean {
      var digits = true;
      for (var i = String.begin; digits && s.hasIndex(i); i = s.next(i)) {
        digits = isDigit(s[i]);
      }
      digits
    }

The [IPv4 parser](https://url.spec.whatwg.org/#concept-ipv4-parser)
takes one to four numbers, separated by dots, with an optional trailing
dot. Each but the last is a byte, and the last fills the bytes left, so
`127.1` is `127.0.0.1`, and `2130706433` is too. The address is a
32-bit number, so it's an `Int64` here, since `Int` is signed 32-bit.
As in the standard, every number must parse before any is checked for
size, so the errors come in its order.

    let parseIpv4(input: String, log: ErrorLog?, at: Int): Int64? {
      let parts = input.split(".").toListBuilder();
      if (parts[parts.length - 1] == "") {
        noteAt(log, "IPv4-empty-part", at);
        if (parts.length > 1) {
          parts.removeLast();
        }
      }
      let count = parts.length;
      if (count > 4) {
        noteAt(log, "IPv4-too-many-parts", at);
        return null;
      }
      var ipv4 = 0i64;
      var tooBig = false;
      var last = 0i64;
      for (var k = 0; k < count; k += 1) {
        let part = parts[k];
        let n = ipv4NumberOrNegative(part);
        if (n < 0i64) {
          noteAt(log, "IPv4-non-numeric-part", at);
          return null;
        }
        if (log != null && part.hasAtLeast(String.begin, part.end, 2) && part[String.begin] == char'0') {
          noteAt(log, "IPv4-non-decimal-part", at);
        }
        if (k < count - 1) {
          tooBig = tooBig || n > 255i64;
          ipv4 = (ipv4 << 8) | n;
        } else {
          last = n;
        }
      }
      if (tooBig || last > 255i64) {
        noteAt(log, "IPv4-out-of-range-part", at);
      }
      if (tooBig) {
        return null;
      }
      let bytesLeft = 5 - count;

The last number must fit in the bytes left.

      if (last >= (1i64 << (8 * bytesLeft))) {
        return null;
      }
      (ipv4 << (8 * bytesLeft)) | last
    }

An [IPv4 number](https://url.spec.whatwg.org/#ipv4-number-parser) is
decimal, octal after a leading `0`, or hex after `0x` or `0X`; `0x`
alone is 0. Numbers can have any number of digits, so past 2³² this
stops growing, which is enough to make the address fail. It's -1 where
the number doesn't parse.

    let ipv4NumberOrNegative(input: String): Int64 {
      var radix = 10;
      var i = String.begin;
      let second = input.next(i);
      if (input.hasIndex(second)) {
        if (input[i] == char'0') {
          let x = input[second];
          if (x == char'x' || x == char'X') {
            radix = 16;
            i = input.next(second);
          } else {
            radix = 8;
            i = second;
          }
        }
      }
      var value = 0i64;
      var valid = !input.isEmpty;
      while (valid && input.hasIndex(i)) {
        let digit = hexValue(input[i]);
        valid = digit >= 0 && digit < radix;
        if (valid && value <= 0xFFFF_FFFFi64) {
          value = value * radix.toInt64() + digit.toInt64();
        }
        i = input.next(i);
      }
      if (valid) { value } else { -1i64 }
    }

The [IPv4 serializer](https://url.spec.whatwg.org/#concept-ipv4-serializer)
writes the four bytes in decimal, separated by dots.

    let serializeIpv4(address: Int64): String {
      let a = ((address >> 24) & 255i64).toInt32Unsafe();
      let b = ((address >> 16) & 255i64).toInt32Unsafe();
      let c = ((address >> 8) & 255i64).toInt32Unsafe();
      let d = (address & 255i64).toInt32Unsafe();
      "${a.toString()}.${b.toString()}.${c.toString()}.${d.toString()}"
    }

## IPv6

The [IPv6 parser](https://url.spec.whatwg.org/#concept-ipv6-parser)
reads eight 16-bit pieces of up to four hex digits each, where `::`
stands for one or more pieces of zeros (once at most), and the last two
pieces may be written as an IPv4 address in plain dotted decimal, as in
`::ffff:192.0.2.1`. The standard reads a list of code points, looking
ahead and back; this walks string indices instead, without copying, and
goes back only to a piece's start, which it keeps.

    let parseIpv6(text: String, log: ErrorLog?, start: Int): List<Int>? {
      let at(i: StringIndex): Int { if (text.hasIndex(i)) { text[i] } else { -1 } }
      let address = [0, 0, 0, 0, 0, 0, 0, 0].toListBuilder();
      var pieceIndex = 0;
      var compress = -1;
      var pointer = String.begin;
      if (at(pointer) == char':') {
        if (at(text.next(pointer)) != char':') {
          noteAt(log, "IPv6-invalid-compression", start);
          return null;
        }
        pointer = text.next(text.next(pointer));
        pieceIndex += 1;
        compress = pieceIndex;
      }
      while (at(pointer) != -1) {
        if (pieceIndex == 8) {
          noteAt(log, "IPv6-too-many-pieces", start);
          return null;
        }
        if (at(pointer) == char':') {
          if (compress != -1) {
            noteAt(log, "IPv6-multiple-compression", start);
            return null;
          }
          pointer = text.next(pointer);
          pieceIndex += 1;
          compress = pieceIndex;
          continue;
        }
        let pieceStart = pointer;
        var value = 0;
        var digits = 0;
        while (digits < 4 && hexValue(at(pointer)) >= 0) {
          value = value * 0x10 + hexValue(at(pointer));
          pointer = text.next(pointer);
          digits += 1;
        }
        if (at(pointer) == char'.') {

An IPv4 address in the last two pieces: four decimal numbers, each a
byte, without leading zeros.

          if (digits == 0) {
            noteAt(log, "IPv4-in-IPv6-invalid-code-point", start);
            return null;
          }
          pointer = pieceStart;
          if (pieceIndex > 6) {
            noteAt(log, "IPv4-in-IPv6-too-many-pieces", start);
            return null;
          }
          var numbersSeen = 0;
          while (at(pointer) != -1) {
            var ipv4Piece = -1;
            if (numbersSeen > 0) {
              if (at(pointer) == char'.' && numbersSeen < 4) {
                pointer = text.next(pointer);
              } else {
                noteAt(log, "IPv4-in-IPv6-invalid-code-point", start);
                return null;
              }
            }
            if (!isDigit(at(pointer))) {
              noteAt(log, "IPv4-in-IPv6-invalid-code-point", start);
              return null;
            }
            while (isDigit(at(pointer))) {
              let number = at(pointer) - char'0';
              if (ipv4Piece == -1) {
                ipv4Piece = number;
              } else if (ipv4Piece == 0) {
                noteAt(log, "IPv4-in-IPv6-invalid-code-point", start);
                return null;
              } else {
                ipv4Piece = ipv4Piece * 10 + number;
              }
              if (ipv4Piece > 255) {
                noteAt(log, "IPv4-in-IPv6-out-of-range-part", start);
                return null;
              }
              pointer = text.next(pointer);
            }
            address[pieceIndex] = address[pieceIndex] * 0x100 + ipv4Piece;
            numbersSeen += 1;
            if (numbersSeen == 2 || numbersSeen == 4) {
              pieceIndex += 1;
            }
          }
          if (numbersSeen != 4) {
            noteAt(log, "IPv4-in-IPv6-too-few-parts", start);
            return null;
          }
          break;
        } else if (at(pointer) == char':') {
          pointer = text.next(pointer);
          if (at(pointer) == -1) {
            noteAt(log, "IPv6-invalid-code-point", start);
            return null;
          }
        } else if (at(pointer) != -1) {
          noteAt(log, "IPv6-invalid-code-point", start);
          return null;
        }
        address[pieceIndex] = value;
        pieceIndex += 1;
      }

With `::`, the pieces after it move to the end, leaving zeros between.
Without it, there must be eight pieces.

      if (compress != -1) {
        var swaps = pieceIndex - compress;
        pieceIndex = 7;
        while (pieceIndex != 0 && swaps > 0) {
          let other = compress + swaps - 1;
          let piece = address[pieceIndex];
          address[pieceIndex] = address[other];
          address[other] = piece;
          pieceIndex -= 1;
          swaps -= 1;
        }
      } else if (pieceIndex != 8) {
        noteAt(log, "IPv6-too-few-pieces", start);
        return null;
      }
      address.toList()
    }

    let isDigit(c: Int): Boolean { c >= char'0' && c <= char'9' }

The [IPv6 serializer](https://url.spec.whatwg.org/#concept-ipv6-serializer)
writes each piece in lowercase hex without leading zeros, and the first
longest run of two or more zero pieces as `::`.

    let serializeIpv6(address: List<Int>): String {
      var compress = -1;
      var bestLength = 1;
      var k = 0;
      while (k < 8) {
        if (address[k] == 0) {
          var end = k;
          while (end < 8 && address[end] == 0) {
            end += 1;
          }
          if (end - k > bestLength) {
            compress = k;
            bestLength = end - k;
          }
          k = end;
        } else {
          k += 1;
        }
      }
      let out = new StringBuilder();
      var ignore0 = false;
      for (var pieceIndex = 0; pieceIndex < 8; pieceIndex += 1) {
        if (ignore0 && address[pieceIndex] == 0) {
          continue;
        }
        ignore0 = false;
        if (compress == pieceIndex) {
          out.append(if (pieceIndex == 0) { "::" } else { ":" });
          ignore0 = true;
          continue;
        }
        appendHex(out, address[pieceIndex]);
        if (pieceIndex != 7) {
          out.append(":");
        }
      }
      out.toString()
    }

Lowercase hex, without leading zeros, written out so every backend
agrees on case.

    let appendHex(out: StringBuilder, n: Int): Void {
      var started = false;
      for (var shift = 12; shift >= 0; shift -= 4) {
        let digit = (n >> shift) & 0xF;
        if (started || digit != 0 || shift == 0) {
          started = true;
          appendCode(out, if (digit < 10) { char'0' + digit } else { char'a' + digit - 10 });
        }
      }
    }
