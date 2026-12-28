# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-28T08:07:36.072597+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `4.66` - Polymarket crypto volume is unusually high.
- 4h_index_leads_crypto: score `1.2554` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.2493` n `13`; crypto_alt avg `0.1698` n `240`; crypto_major avg `0.1701` n `8`; equity avg `0.2241` n `206`; fx avg `-0.0022` n `6`; index avg `0.0361` n `27`; metal avg `0.0986` n `21`; unknown avg `0.7982` n `1274`
- 1h: commodity avg `-0.1334` n `13`; crypto_alt avg `-0.6874` n `240`; crypto_major avg `-0.8312` n `8`; equity avg `-0.6198` n `206`; fx avg `0.0301` n `6`; index avg `-0.0383` n `27`; metal avg `-0.1171` n `21`; unknown avg `0.3999` n `1272`
- 4h: commodity avg `-0.095` n `13`; crypto_alt avg `-1.3581` n `240`; crypto_major avg `-1.3418` n `8`; equity avg `-1.5285` n `206`; fx avg `0.0859` n `6`; index avg `-0.0864` n `27`; metal avg `-0.0145` n `21`; unknown avg `0.1572` n `1242`
- 24h: commodity avg `-0.4898` n `13`; crypto_alt avg `-3.6381` n `240`; crypto_major avg `-3.0728` n `8`; equity avg `-2.397` n `206`; fx avg `0.0969` n `6`; index avg `-0.162` n `27`; metal avg `-0.4119` n `21`; unknown avg `163.5132` n `1071`

## Correlations

- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1297`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1275`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1138`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1129`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1118`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1096`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1031`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.1022`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0998`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0994`, n `668`, weak_sample_signal
