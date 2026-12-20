# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-20T23:22:35.462575+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.1103` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0016` n `13`; crypto_alt avg `0.0999` n `240`; crypto_major avg `0.1074` n `8`; equity avg `-0.0453` n `170`; fx avg `0.0016` n `6`; index avg `-0.0046` n `27`; metal avg `0.0162` n `21`; unknown avg `0.234` n `1291`
- 1h: commodity avg `-0.0735` n `13`; crypto_alt avg `-0.305` n `240`; crypto_major avg `-0.3149` n `8`; equity avg `0.1595` n `170`; fx avg `-0.0061` n `6`; index avg `0.0252` n `27`; metal avg `0.1659` n `21`; unknown avg `-0.1702` n `1249`
- 4h: commodity avg `-0.0861` n `13`; crypto_alt avg `-1.2387` n `240`; crypto_major avg `-1.1037` n `8`; equity avg `-0.0789` n `170`; fx avg `-0.0518` n `6`; index avg `0.0066` n `27`; metal avg `0.1543` n `21`; unknown avg `222.9387` n `1085`
- 24h: commodity avg `-0.0887` n `13`; crypto_alt avg `-2.4088` n `240`; crypto_major avg `-1.3672` n `8`; equity avg `-0.3236` n `170`; fx avg `-0.0556` n `6`; index avg `-0.0015` n `27`; metal avg `0.1524` n `21`; unknown avg `0.4049` n `1006`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1135`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0884`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0841`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0837`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0732`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0704`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0702`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0653`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0635`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0576`, n `668`, weak_sample_signal
