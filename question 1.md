**Question 1**

**Prompt :**

Act as an expert Python developer and cybersecurity engineer. Create a secure Python function named validate_login for processing user authentication data while following industry-standard security best practices.

The function must meet the following requirements:

1\. Function Parameters

- Accept email and password as input parameters.
- Use appropriate type hints for all parameters.

2\. Input Validation

- Validate the email format using regular expressions.
- Ensure the email is not empty and follows a valid email structure.
- Check that the password is not empty and meets minimum password security requirements.
- Reject invalid input safely without exposing sensitive information.

3\. Password Security

- Use the bcrypt library for password hashing and verification.
- Use a secure salt with a work factor equivalent to 12 rounds.
- Never store or log plain-text passwords.
- Compare the submitted password against the stored password hash using bcrypt verification.
- Never hash a password again during login and compare the resulting hashes directly.

4\. Rate Limiting and Brute-Force Protection

- Implement rate-limiting considerations to prevent repeated failed login attempts.
- Limit login attempts per account and consider IP-based throttling.
- Introduce temporary account lockout or increasing delays after repeated failures.
- Use a secure, shared rate-limiting mechanism for production environments.

5\. Error Handling

- Handle common edge cases, including:
- Missing email or password.
- Invalid email format.
- Incorrect password.
- Non-existent user account.
- Database connection failures.
- Invalid or corrupted password hashes.
- Rate-limit violations.
- Use appropriate exception handling with try-except blocks.
- Return consistent authentication error messages to prevent user enumeration.

6\. Return Values

- Return a clear success or failure response.
- Use appropriate status indicators and safe error messages.
- Never expose passwords, password hashes, database details, or internal system errors.

7\. Code Quality

- Follow Python PEP 8 coding standards.
- Include comprehensive docstrings explaining parameters, return types, and exceptions.
- Use meaningful variable and function names.
- Include type hints and modular, reusable code.

8\. Security Best Practices

- Use parameterized database queries to prevent SQL injection.
- Avoid logging sensitive authentication information.
- Use HTTPS for transmitting authentication credentials.
- Ensure rate limiting and account lockout mechanisms cannot easily be bypassed.
- Keep security-sensitive configuration outside the source code.

9\. Expected Output

- Provide the complete Python implementation.
- Include the required library imports.
- Explain how bcrypt password verification works.
- Include example function calls.
- Provide sample outputs for successful login, invalid credentials, and rate-limit violations.
- Include basic unit tests for valid and invalid authentication scenarios.

Ensure that the implementation is suitable as a secure starting point for a production authentication system and clearly identify any components that require integration with a database or distributed rate-limiting service.

**CODE🡪**

```
import re
import bcrypt
import logging
from dataclasses import dataclass
from typing import Optional, Protocol
logger = logging.getLogger(__name__)
BCRYPT_ROUNDS = 12
MAX_EMAIL_LENGTH = 254
MAX_PASSWORD_BYTES = 72
EMAIL_PATTERN = re.compile(
    r"^[A-Za-z0-9.!#$%&'*+/=?^_`{|}~-]+"
    r"@[A-Za-z0-9](?:[A-Za-z0-9-]*[A-Za-z0-9])?"
    r"(?:\.[A-Za-z0-9](?:[A-Za-z0-9-]*[A-Za-z0-9])?)+$"
)
# --------------------------------------------------
# Authentication response
# --------------------------------------------------
@dataclass(frozen=True)
class LoginResult:
    success: bool
    status: str
    message: str
# --------------------------------------------------
# Database interface
# --------------------------------------------------
class UserRepository(Protocol):
    def get_password_hash(self, email: str) -> Optional[bytes]:
        """
        Retrieve a stored password hash.
        Implement this using a parameterized database query.
        Return None when the account does not exist.
        """
        ...
# --------------------------------------------------
# Rate limiter interface
# --------------------------------------------------
class RateLimiter(Protocol):
    def is_limited(
        self,
        email: str,
        ip_address: str
    ) -> bool:
        """
        Check account-level and IP-level restrictions.
        Production implementations should use an atomic,
        shared Redis or equivalent distributed backend.
        """
        ...
    def record_failure(
        self,
        email: str,
        ip_address: str
    ) -> None:
        """Record a failed authentication attempt."""
        ...
    def reset(
        self,
        email: str,
        ip_address: str
    ) -> None:
        """Reset applicable failure counters."""
        ...
# --------------------------------------------------
# Input validation
# --------------------------------------------------
def validate_inputs(
    email: Optional[str],
    password: Optional[str]
) -> bool:
    """
    Validate login input.
    Checks email structure and ensures the password is
    nonempty and within bcrypt's supported byte limit.
    Password complexity rules should be enforced when
    creating or changing passwords, not during login.
    """
    if not isinstance(email, str):
        return False
    if not isinstance(password, str):
        return False
    email = email.strip()
    if not email or len(email) > MAX_EMAIL_LENGTH:
        return False
    if not EMAIL_PATTERN.fullmatch(email):
        return False
    if not password:
        return False
    try:
        password_bytes = password.encode("utf-8")
    except UnicodeEncodeError:
        return False
    if len(password_bytes) > MAX_PASSWORD_BYTES:
        return False
    return True
# --------------------------------------------------
# Password hashing utility
# --------------------------------------------------
def hash_password(password: str) -> bytes:
    """
    Hash a new password using bcrypt.
    This function is for registration and password
    changes, NOT for login verification.
    Args:
        password: Plain-text password.
    Returns:
        bytes: Salted bcrypt password hash.
    Raises:
        ValueError: If the password is empty or too long.
    """
    if not isinstance(password, str) or not password:
        raise ValueError("Invalid password.")
    password_bytes = password.encode("utf-8")
    if len(password_bytes) > MAX_PASSWORD_BYTES:
        raise ValueError("Password exceeds supported length.")
    salt = bcrypt.gensalt(rounds=BCRYPT_ROUNDS)
    return bcrypt.hashpw(password_bytes, salt)
# --------------------------------------------------
# Main authentication function
# --------------------------------------------------
def validate_login(
    email: Optional[str],
    password: Optional[str],
    ip_address: str,
    user_repository: UserRepository,
    rate_limiter: RateLimiter,
    dummy_password_hash: bytes
) -> LoginResult:
    """
    Authenticate a user securely.
    Args:
        email: User's registered email address.
        password: Submitted plain-text password.
        ip_address: Client IP address obtained from a
            trusted proxy or network connection.
        user_repository: Database repository implementing
            UserRepository.
        rate_limiter: Shared rate limiter implementing
            RateLimiter.
        dummy_password_hash: Valid precomputed bcrypt hash
            used for nonexistent accounts to reduce timing
            differences.
    Returns:
        LoginResult: Safe authentication status and message.
    Notes:
        - Does not store or log plain-text passwords.
        - Uses bcrypt verification rather than rehashing.
        - Applies account and IP-based throttling.
        - Does not reveal whether an account exists.
        - Database and rate-limiter exceptions are handled
          without exposing internal error details.
    """
    generic_error = LoginResult(
        success=False,
        status="authentication_failed",
        message="Invalid email or password."
    )
    rate_limit_error = LoginResult(
        success=False,
        status="rate_limited",
        message="Too many login attempts. Please try again later."
    )
    service_error = LoginResult(
        success=False,
        status="service_unavailable",
        message="Authentication service temporarily unavailable."
    )
    # 1. Validate input.
    if not validate_inputs(email, password):
        return generic_error
    if not isinstance(ip_address, str) or not ip_address:
        return generic_error
    normalized_email = email.strip().lower()
    # 2. Check rate limits.
    try:
        if rate_limiter.is_limited(
            normalized_email,
            ip_address
        ):
            return rate_limit_error
    except Exception:
        logger.error("Authentication rate limiter unavailable.")
        return service_error
    # 3. Retrieve the user's stored password hash.
    try:
        stored_hash = user_repository.get_password_hash(
            normalized_email
        )
    except Exception:
        logger.error("Authentication database operation failed.")
        return service_error
    # 4. Verify password.
    #
    # Use a dummy hash for nonexistent accounts to reduce
    # timing differences between existing and nonexistent users.
    password_bytes = password.encode("utf-8")
    if stored_hash is None:
        hash_to_check = dummy_password_hash
    else:
        hash_to_check = stored_hash
    if not isinstance(hash_to_check, bytes):
        logger.error("Invalid password hash storage format.")
        return service_error
    try:
        password_matches = bcrypt.checkpw(
            password_bytes,
            hash_to_check
        )
    except (ValueError, TypeError):
        logger.error("Password hash verification failed.")
        return service_error
    # 5. Handle unsuccessful authentication.
    if stored_hash is None or not password_matches:
        try:
            rate_limiter.record_failure(
                normalized_email,
                ip_address
            )
        except Exception:
            logger.error("Failed to update login failure counters.")
            return service_error
        return generic_error
    # 6. Successful authentication.
    #
    # Reset account and applicable IP failure counters.
    try:
        rate_limiter.reset(
            normalized_email,
            ip_address
        )
    except Exception:
        logger.error("Failed to reset login failure counters.")
        return service_error
    return LoginResult(
        success=True,
        status="success",
        message="Authentication successful."
    )
from unittest.mock import Mock
# Create mock database and rate limiter
repository = Mock()
rate_limiter = Mock()
# Test password
password = "StrongPassword123!"
# Generate password hash
stored_hash = hash_password(password)
# Configure mock database
repository.get_password_hash.return_value = stored_hash
# Allow login attempts
rate_limiter.is_limited.return_value = False
# Create dummy hash
dummy_hash = hash_password("dummy-password")
# Call login function
result = validate_login(
    email="user@example.com",
    password=password,
    ip_address="192.0.2.10",
    user_repository=repository,
    rate_limiter=rate_limiter,
    dummy_password_hash=dummy_hash
)
# Display result
print(result)
```

**OUTPUT🡪**

**![](data:image/png;base64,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kDoCEwAAAACpIzABAAAAkDoCEwAAAACpIzABAAAAkDoCEwAAAACpIzABAAAAkDoCEwAAAACpIzABAAAAkDoCEwAAAACpIzABAAAAkDoCEwAAAACpIzABAAAAkDoCEwAAAACpIzABAAAAkDoCEwAAAACpIzABAAAAkDoCEwAAAACpIzABAAAAkDoCEwAAAACpIzABAAAAkDoCEwAAAACpIzABAAAAkDoCEwAAAACpIzABAAAAkDoCEwAAAACpIzABAAAAkDoCEwAAAACpIzABAAAAkDoCEwAAAACpIzABAAAAkDoCEwAAAACpIzABAAAAkDoCEwAAAACpIzABAAAAkDoCEwAAAACpIzABAAAAkDoCEwAAAACpIzABAAAAkDoCEwAAAACpIzABAAAAkDoCEwAAAACpIzABAAAAkDoCEwAAAACpIzABAAAAkDoCEwAAAACpIzABAAAAkDoCEwAAAACpIzABAAAAkDoCEwAAAACpIzABAAAAkDoCEwAAAACpIzABAAAAkDoCEwAAAACpIzABAAAAkDoCEwAAAACpIzABAAAAkDoCEwAAAACpIzABAAAAkDoCEwAAAACpIzABAAAAkDoCEwAAAAApE/n/H8FfKprZPjEAAAAASUVORK5CYII=)**