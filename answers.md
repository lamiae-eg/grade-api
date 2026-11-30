Q1.
Two tests in tests/test_grades.py:
test_coefficients_are_used checks that coefficients change the result and that it is rounded to two decimals: (14×2 + 9×1) / 3 = 12.33.
test_pass_mark_is_inclusive checks that the pass mark is inclusive: exactly 10 is "validated", and 9.99 is "not validated".
test_invalid_values_are_rejected[-1]: Verifies that a negative grade (-1) is rejected with a ValueError.
If >= is changed to > in module_status: test_pass_mark_is_inclusive would fail because a grade of 10 would return "not validated" instead of "validated".

Q2.
The value 3.10 could be interpreted as the number 3.1 instead of the Python version 3.10. Therefore, quotation marks are necessary to preserve the correct version.

Q3.
The tests test_coefficients_are_used and test_average_endpoint failed because the rounding function returned 12 instead of 12.33. Without automated tests, users would have received inaccurate average values from the API.

Q4.
Tags: sha-d98f5e5 and main
The SHA tag identifies the exact commit from which the image was built.
why useful in production: It tells you which exact commit and source code version are running in production, making it easier to trace issues and roll back to a known-good image if something goes wrong.

Q5.
The image was built by GitHub Actions on a hosted runner: runs-on: ubuntu-latest, a clean ephemeral linux/amd64 machine. 

That is better than a local image because the runner contains only what is in Git, every build is the same, and the architecture matches typical servers. An Apple Silicon laptop would build linux/arm64 (the warning in the lab), which does not match production.

It also avoids differences between local machines and their operating systems or architectures.

Q6.
docker/metadata-action adds OCI(Open Container Initiative) labels, including:
"org.opencontainers.image.created":"2026-11-30T10:40:16.268Z",
"org.opencontainers.image.description":"",
"org.opencontainers.image.licenses":"",
"org.opencontainers.image.revision":"d98f5e52a2177e77bb8f22593148216d9dc6849d",
"org.opencontainers.image.source":"https://github.com/lamiae-eg/grade-api",
"org.opencontainers.image.title":"grade-api",
"org.opencontainers.image.url":"https://github.com/lamiae-eg/grade-api",
"org.opencontainers.image.version":"1.0.0"

How do they link the image back to the source code?
OCI labels store the GitHub repositry URL (source) and the exact commit ID (revision) link the image back to the exact source commit.