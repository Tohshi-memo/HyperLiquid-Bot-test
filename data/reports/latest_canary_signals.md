# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-23T04:22:29.496731+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.4615` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.017` n `13`; crypto_alt avg `0.1913` n `240`; crypto_major avg `0.0129` n `8`; equity avg `-0.0041` n `188`; fx avg `-0.0043` n `6`; index avg `0.003` n `27`; metal avg `-0.0362` n `21`; unknown avg `-0.0329` n `1372`
- 1h: commodity avg `-0.0589` n `13`; crypto_alt avg `0.1412` n `240`; crypto_major avg `-0.034` n `8`; equity avg `-0.0264` n `188`; fx avg `-0.0259` n `6`; index avg `0.0046` n `27`; metal avg `-0.1242` n `21`; unknown avg `0.0505` n `1338`
- 4h: commodity avg `-0.1307` n `13`; crypto_alt avg `-1.0457` n `240`; crypto_major avg `-1.5785` n `8`; equity avg `-0.9416` n `188`; fx avg `-0.0561` n `6`; index avg `-0.117` n `27`; metal avg `-0.188` n `21`; unknown avg `1.3692` n `1338`
- 24h: commodity avg `0.5434` n `13`; crypto_alt avg `0.4136` n `240`; crypto_major avg `1.2473` n `8`; equity avg `-1.9571` n `188`; fx avg `-0.0128` n `6`; index avg `-0.1129` n `27`; metal avg `-0.1671` n `21`; unknown avg `2.8428` n `1020`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1231`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1157`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0898`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `-0.0742`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0668`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0643`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0641`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0614`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0602`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.059`, n `668`, weak_sample_signal
