# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-02T13:22:25.917660+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.88` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0181` n `13`; crypto_alt avg `0.1533` n `240`; crypto_major avg `0.1649` n `8`; equity avg `0.0779` n `212`; fx avg `0.0507` n `6`; index avg `0.0078` n `27`; metal avg `0.0332` n `21`; unknown avg `0.4247` n `1556`
- 1h: commodity avg `0.0686` n `13`; crypto_alt avg `-0.1261` n `240`; crypto_major avg `-0.2255` n `8`; equity avg `0.0082` n `212`; fx avg `-0.0212` n `6`; index avg `0.0028` n `27`; metal avg `0.0318` n `21`; unknown avg `9.6003` n `1530`
- 4h: commodity avg `0.7985` n `13`; crypto_alt avg `0.0571` n `240`; crypto_major avg `0.1645` n `8`; equity avg `0.0549` n `212`; fx avg `-0.0181` n `6`; index avg `0.0026` n `27`; metal avg `0.0667` n `21`; unknown avg `9.1109` n `1501`
- 24h: commodity avg `2.9824` n `13`; crypto_alt avg `-5.1301` n `240`; crypto_major avg `-4.4485` n `8`; equity avg `-2.2099` n `212`; fx avg `-0.0383` n `6`; index avg `-0.3246` n `27`; metal avg `-0.1432` n `21`; unknown avg `2.4602` n `1055`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.3349`, n `668`, moderate_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.2008`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1968`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.1891`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1726`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1455`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1411`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.126`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1122`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1115`, n `668`, weak_sample_signal
