# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-29T07:37:32.228278+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.12` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.1121` n `13`; crypto_alt avg `-0.0261` n `240`; crypto_major avg `-0.0902` n `8`; equity avg `0.0116` n `206`; fx avg `0.0099` n `6`; index avg `0.0012` n `27`; metal avg `-0.0204` n `21`; unknown avg `1.759` n `1408`
- 1h: commodity avg `-0.0159` n `13`; crypto_alt avg `-0.1334` n `240`; crypto_major avg `-0.3817` n `8`; equity avg `0.0705` n `206`; fx avg `-0.0144` n `6`; index avg `-0.0043` n `27`; metal avg `-0.0034` n `21`; unknown avg `1.4778` n `1384`
- 4h: commodity avg `-0.0641` n `13`; crypto_alt avg `-0.2055` n `240`; crypto_major avg `-0.497` n `8`; equity avg `0.0464` n `206`; fx avg `-0.059` n `6`; index avg `0.0075` n `27`; metal avg `0.1554` n `21`; unknown avg `0.7312` n `1332`
- 24h: commodity avg `-0.3447` n `13`; crypto_alt avg `1.5612` n `240`; crypto_major avg `1.3092` n `8`; equity avg `2.0886` n `206`; fx avg `-0.106` n `6`; index avg `0.2069` n `27`; metal avg `0.4267` n `21`; unknown avg `6.6624` n `928`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1431`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1277`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.1266`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1258`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.1222`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1029`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0947`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0918`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0912`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.0856`, n `668`, weak_sample_signal
