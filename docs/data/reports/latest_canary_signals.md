# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-03T07:37:28.634824+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_equity_divergence: score `-3.9611` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 4h_index_leads_crypto: score `3.9341` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_metal_divergence: score `-3.9117` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_commodity_crypto_divergence: score `-3.8846` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 1h_index_leads_crypto: score `1.4674` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0022` n `13`; crypto_alt avg `0.0579` n `240`; crypto_major avg `0.2443` n `8`; equity avg `0.0949` n `168`; fx avg `0.013` n `6`; index avg `0.0127` n `27`; metal avg `-0.0094` n `21`; unknown avg `158.968` n `1263`
- 1h: commodity avg `-0.0303` n `13`; crypto_alt avg `-1.3475` n `240`; crypto_major avg `-1.5196` n `8`; equity avg `-0.3112` n `168`; fx avg `0.0125` n `6`; index avg `-0.0522` n `27`; metal avg `-0.0712` n `21`; unknown avg `0.2604` n `1245`
- 4h: commodity avg `-0.0982` n `13`; crypto_alt avg `-3.0692` n `240`; crypto_major avg `-3.9828` n `8`; equity avg `-0.0217` n `168`; fx avg `0.0565` n `6`; index avg `-0.0487` n `27`; metal avg `-0.0711` n `21`; unknown avg `4.0109` n `1189`
- 24h: commodity avg `-0.2548` n `13`; crypto_alt avg `-3.3739` n `240`; crypto_major avg `-5.4688` n `8`; equity avg `2.688` n `168`; fx avg `-0.1672` n `6`; index avg `0.1997` n `27`; metal avg `0.9963` n `21`; unknown avg `229.0016` n `959`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.106`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0908`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0789`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0592`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0574`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0508`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0496`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0493`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.046`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0423`, n `668`, weak_sample_signal
