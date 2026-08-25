# Double-Blind Redaction Policy

The public review package removes fields that could reveal author identity or
allow a reviewer to infer the authors through upstream patch search.

Removed or generalized fields include:

- commit hashes, parent commits, and source hashes;
- mailing-list URLs, message identifiers, and patch discussion links;
- author, reviewer, reporter, signer, and maintainer names or email addresses;
- verbatim patch subjects, exact hunk context, exact Linux source paths,
  function names, line numbers, and source expressions;
- local machine paths and internal working-directory names.

Public-fix rows are therefore descriptors rather than linked upstream evidence.
The linked evidence is suitable for a camera-ready artifact, not for anonymous
review.
