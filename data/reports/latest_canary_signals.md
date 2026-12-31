# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-31T06:37:24.814535+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0196` n `13`; crypto_alt avg `0.0269` n `240`; crypto_major avg `-0.0055` n `8`; equity avg `-0.2368` n `206`; fx avg `-0.0093` n `6`; index avg `-0.012` n `27`; metal avg `-0.0111` n `21`; unknown avg `0.0866` n `1507`
- 1h: commodity avg `-0.0162` n `13`; crypto_alt avg `0.1474` n `240`; crypto_major avg `0.0467` n `8`; equity avg `-0.2191` n `206`; fx avg `-0.0064` n `6`; index avg `-0.0184` n `27`; metal avg `-0.0019` n `21`; unknown avg `1.1864` n `1465`
- 4h: commodity avg `0.0943` n `13`; crypto_alt avg `0.5403` n `240`; crypto_major avg `0.8306` n `8`; equity avg `-0.143` n `206`; fx avg `-0.0384` n `6`; index avg `-0.0161` n `27`; metal avg `1.0388` n `21`; unknown avg `1.4538` n `1439`
- 24h: commodity avg `0.3852` n `13`; crypto_alt avg `3.3399` n `240`; crypto_major avg `3.6668` n `8`; equity avg `-0.9742` n `206`; fx avg `-0.1641` n `6`; index avg `-0.1827` n `27`; metal avg `0.802` n `21`; unknown avg `13.8412` n `1094`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1744`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1688`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1378`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1348`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1161`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1119`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.1116`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.1072`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1057`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1026`, n `668`, weak_sample_signal
