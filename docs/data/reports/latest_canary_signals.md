# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-30T00:23:11.806620+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0092` n `13`; crypto_alt avg `-0.0013` n `240`; crypto_major avg `-0.0538` n `8`; equity avg `-0.0087` n `206`; fx avg `0.0028` n `6`; index avg `-0.008` n `27`; metal avg `0.0139` n `21`; unknown avg `0.2008` n `1510`
- 1h: commodity avg `-0.017` n `13`; crypto_alt avg `0.0612` n `240`; crypto_major avg `0.0006` n `8`; equity avg `-0.1291` n `206`; fx avg `0.0408` n `6`; index avg `-0.0168` n `27`; metal avg `-0.0158` n `21`; unknown avg `0.6753` n `1460`
- 4h: commodity avg `0.0046` n `13`; crypto_alt avg `0.3599` n `240`; crypto_major avg `0.226` n `8`; equity avg `-0.2421` n `206`; fx avg `0.0239` n `6`; index avg `-0.0246` n `27`; metal avg `0.0052` n `21`; unknown avg `-0.115` n `1236`
- 24h: commodity avg `-0.2714` n `13`; crypto_alt avg `-0.122` n `240`; crypto_major avg `-2.1331` n `8`; equity avg `-1.5223` n `206`; fx avg `-0.1548` n `6`; index avg `-0.1328` n `27`; metal avg `-0.3533` n `21`; unknown avg `0.3678` n `1096`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1617`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1418`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1352`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1192`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.1047`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.0931`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.0915`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0885`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.086`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0857`, n `668`, weak_sample_signal
