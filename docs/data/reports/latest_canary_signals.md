# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-27T12:37:35.079080+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- risk_on_context: score `70.0` - Risk-on score is high; shorts need stricter confirmation.

## Class Returns

- 15m: commodity avg `0.0118` n `13`; crypto_alt avg `0.058` n `240`; crypto_major avg `0.0444` n `8`; equity avg `0.0254` n `206`; fx avg `-0.0003` n `6`; index avg `-0.0003` n `27`; metal avg `-0.0026` n `21`; unknown avg `-0.2611` n `1373`
- 1h: commodity avg `0.0091` n `13`; crypto_alt avg `0.0904` n `240`; crypto_major avg `0.0773` n `8`; equity avg `0.0797` n `206`; fx avg `0.0139` n `6`; index avg `0.0006` n `27`; metal avg `0.0018` n `21`; unknown avg `-0.0422` n `1329`
- 4h: commodity avg `-0.0056` n `13`; crypto_alt avg `-0.1307` n `240`; crypto_major avg `-0.2669` n `8`; equity avg `0.0172` n `206`; fx avg `0.0204` n `6`; index avg `0.0072` n `27`; metal avg `0.0059` n `21`; unknown avg `2.1708` n `1329`
- 24h: commodity avg `-0.0388` n `13`; crypto_alt avg `0.3507` n `240`; crypto_major avg `0.4411` n `8`; equity avg `0.4873` n `203`; fx avg `0.0011` n `6`; index avg `0.0133` n `27`; metal avg `0.0544` n `21`; unknown avg `262.1838` n `1051`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.117`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0952`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0908`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0887`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0881`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0856`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.084`, n `668`, weak_sample_signal
- market_context_score -> index_forward_1h_return_pct: corr `0.0802`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `-0.0797`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0797`, n `668`, weak_sample_signal
