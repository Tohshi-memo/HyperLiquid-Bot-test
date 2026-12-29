# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-29T22:37:33.055545+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0027` n `13`; crypto_alt avg `-0.3244` n `240`; crypto_major avg `-0.4041` n `8`; equity avg `-0.0452` n `206`; fx avg `-0.0025` n `6`; index avg `-0.001` n `27`; metal avg `-0.0131` n `21`; unknown avg `1.1177` n `1500`
- 1h: commodity avg `0.0308` n `13`; crypto_alt avg `0.1992` n `240`; crypto_major avg `0.1756` n `8`; equity avg `-0.1198` n `206`; fx avg `0.0052` n `6`; index avg `0.0016` n `27`; metal avg `0.0195` n `21`; unknown avg `0.536` n `1448`
- 4h: commodity avg `-0.0288` n `13`; crypto_alt avg `0.3523` n `240`; crypto_major avg `0.2332` n `8`; equity avg `-0.2074` n `206`; fx avg `-0.0003` n `6`; index avg `0.0019` n `27`; metal avg `-0.009` n `21`; unknown avg `0.7709` n `1156`
- 24h: commodity avg `-0.3387` n `13`; crypto_alt avg `0.4596` n `240`; crypto_major avg `-1.4908` n `8`; equity avg `-1.1766` n `206`; fx avg `-0.2024` n `6`; index avg `-0.0939` n `27`; metal avg `-0.1948` n `21`; unknown avg `1.6687` n `1112`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1586`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1402`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1361`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1199`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.1051`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.0926`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.0926`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0877`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0858`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.085`, n `668`, weak_sample_signal
