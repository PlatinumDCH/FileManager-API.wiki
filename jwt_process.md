`class BaseWJTService(IBaseJWTService):`
    `SECRET_KEY`
    `ALGORITHM`
    `DEFAULT_EXPIRATION = 45  # minutes`

    `async def create_token(`
        `self, data: dict, expires_delta: Optional[float], token_type: str, time_unit: str = "minutes"`
    `):`
        `return jwt.encode(to_encode, self.SECRET_KEY, self.ALGORITHM)`

    `async def decode_token(self, token: str, token_type: str) -> str:`
        `return user email or Exception`


`class AccessTokenService(BaseWJTService):`
    `async def create_access_token():`
        `pass`


`class RefreshTokenService(BaseWJTService):`
    `async def create_refresh_token():`
        `pass`


`class EmailTokenService(BaseWJTService):`
    `async def create_email_token():`
        `pass`


`class ResetPasseordService(BaseWJTService):`
    `async def create_re_pass_token():`
        `pass`

