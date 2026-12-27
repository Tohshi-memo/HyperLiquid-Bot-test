# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-27T13:52:33.266129+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- risk_on_context: score `70.0` - Risk-on score is high; shorts need stricter confirmation.

## Class Returns

- 15m: commodity avg `0.0103` n `13`; crypto_alt avg `0.1123` n `240`; crypto_major avg `0.1928` n `8`; equity avg `0.0133` n `206`; fx avg `-0.0016` n `6`; index avg `-0.0051` n `27`; metal avg `0.0028` n `21`; unknown avg `-0.5857` n `1373`
- 1h: commodity avg `0.011` n `13`; crypto_alt avg `-0.4585` n `240`; crypto_major avg `-0.5829` n `8`; equity avg `-0.1198` n `206`; fx avg `-0.0146` n `6`; index avg `-0.0126` n `27`; metal avg `-0.002` n `21`; unknown avg `2.9294` n `1349`
- 4h: commodity avg `0.0259` n `13`; crypto_alt avg `-0.6201` n `240`; crypto_major avg `-0.5507` n `8`; equity avg `-0.0736` n `206`; fx avg `-0.0053` n `6`; index avg `-0.0079` n `27`; metal avg `0.0016` n `21`; unknown avg `3.9903` n `1329`
- 24h: commodity avg `-0.0261` n `13`; crypto_alt avg `-0.4516` n `240`; crypto_major avg `-0.434` n `8`; equity avg `0.3564` n `203`; fx avg `-0.0292` n `6`; index avg `-0.0036` n `27`; metal avg `0.0436` n `21`; unknown avg `153.3245` n `1051`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1154`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0931`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0925`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0897`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0848`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0813`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0799`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0794`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0785`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.077`, n `668`, weak_sample_signal
