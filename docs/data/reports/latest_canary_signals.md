# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-30T22:52:31.561259+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0206` n `13`; crypto_alt avg `-0.1008` n `240`; crypto_major avg `-0.0047` n `8`; equity avg `0.0004` n `206`; fx avg `0.0001` n `6`; index avg `0.001` n `27`; metal avg `-0.0031` n `21`; unknown avg `4.5817` n `1501`
- 1h: commodity avg `0.0163` n `13`; crypto_alt avg `0.8206` n `240`; crypto_major avg `0.7528` n `8`; equity avg `0.1853` n `206`; fx avg `0.0165` n `6`; index avg `0.0061` n `27`; metal avg `0.0035` n `21`; unknown avg `2.3422` n `1455`
- 4h: commodity avg `0.1999` n `13`; crypto_alt avg `1.0321` n `240`; crypto_major avg `1.4295` n `8`; equity avg `0.2401` n `206`; fx avg `0.0117` n `6`; index avg `0.0024` n `27`; metal avg `0.0177` n `21`; unknown avg `1.5634` n `1199`
- 24h: commodity avg `-0.4742` n `13`; crypto_alt avg `2.0785` n `240`; crypto_major avg `1.3568` n `8`; equity avg `-0.4689` n `206`; fx avg `-0.0607` n `6`; index avg `-0.1028` n `27`; metal avg `-0.2224` n `21`; unknown avg `1.7334` n `1150`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1848`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1744`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1438`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.137`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1349`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1293`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1113`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1106`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.104`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.0939`, n `668`, weak_sample_signal
