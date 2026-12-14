# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-14T16:52:47.111523+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0004` n `13`; crypto_alt avg `-0.6046` n `240`; crypto_major avg `-0.6629` n `8`; equity avg `-0.6987` n `169`; fx avg `-0.0021` n `6`; index avg `-0.0935` n `27`; metal avg `-0.0534` n `21`; unknown avg `0.3661` n `1281`
- 1h: commodity avg `-0.1529` n `13`; crypto_alt avg `-1.0747` n `240`; crypto_major avg `-0.8024` n `8`; equity avg `-1.2588` n `169`; fx avg `0.0007` n `6`; index avg `-0.1334` n `27`; metal avg `-0.1216` n `21`; unknown avg `4.7044` n `1253`
- 4h: commodity avg `-0.0774` n `13`; crypto_alt avg `-1.1201` n `240`; crypto_major avg `-0.9475` n `8`; equity avg `-0.3852` n `169`; fx avg `-0.0746` n `6`; index avg `-0.051` n `27`; metal avg `-0.5382` n `21`; unknown avg `-0.0517` n `1249`
- 24h: commodity avg `-0.1344` n `13`; crypto_alt avg `-1.1687` n `240`; crypto_major avg `-1.2324` n `8`; equity avg `-1.0703` n `169`; fx avg `-0.0867` n `6`; index avg `-0.0677` n `27`; metal avg `-0.8251` n `21`; unknown avg `1.2709` n `1017`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1709`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1216`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1151`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1136`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1123`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1121`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1072`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1036`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0949`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0811`, n `668`, weak_sample_signal
