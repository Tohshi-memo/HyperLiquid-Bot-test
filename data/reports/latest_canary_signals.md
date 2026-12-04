# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-04T09:22:26.910874+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.2972` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0397` n `13`; crypto_alt avg `0.3051` n `240`; crypto_major avg `0.0678` n `8`; equity avg `-0.028` n `169`; fx avg `0.0202` n `6`; index avg `-0.0107` n `27`; metal avg `-0.005` n `21`; unknown avg `0.1619` n `1267`
- 1h: commodity avg `-0.1149` n `13`; crypto_alt avg `0.6505` n `240`; crypto_major avg `0.1775` n `8`; equity avg `0.2562` n `169`; fx avg `-0.0224` n `6`; index avg `0.0127` n `27`; metal avg `0.0665` n `21`; unknown avg `12.406` n `1183`
- 4h: commodity avg `-0.2106` n `13`; crypto_alt avg `-0.8581` n `240`; crypto_major avg `-1.3414` n `8`; equity avg `-0.103` n `169`; fx avg `0.0597` n `6`; index avg `-0.0442` n `27`; metal avg `-0.1172` n `21`; unknown avg `187.4451` n `1149`
- 24h: commodity avg `-0.6523` n `13`; crypto_alt avg `-1.3559` n `240`; crypto_major avg `-2.6473` n `8`; equity avg `-1.6979` n `169`; fx avg `-0.0077` n `6`; index avg `-0.2614` n `27`; metal avg `-0.5699` n `21`; unknown avg `436.6454` n `968`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1065`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.092`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0843`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0833`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0785`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0696`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0651`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0644`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0642`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0638`, n `668`, weak_sample_signal
