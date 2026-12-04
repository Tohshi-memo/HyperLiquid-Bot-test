# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-04T02:07:27.906612+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_equity_divergence: score `-1.6145` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 1h_index_leads_crypto: score `1.3537` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_index_leads_crypto: score `1.1054` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0344` n `13`; crypto_alt avg `-0.1957` n `240`; crypto_major avg `-0.2615` n `8`; equity avg `-0.2172` n `169`; fx avg `0.0115` n `6`; index avg `-0.0205` n `27`; metal avg `-0.0756` n `21`; unknown avg `167.8901` n `1247`
- 1h: commodity avg `-0.0325` n `13`; crypto_alt avg `-0.8391` n `240`; crypto_major avg `-1.4094` n `8`; equity avg `-0.4692` n `169`; fx avg `0.0579` n `6`; index avg `-0.0557` n `27`; metal avg `-0.2204` n `21`; unknown avg `6.7182` n `1235`
- 4h: commodity avg `0.0009` n `13`; crypto_alt avg `-0.8806` n `240`; crypto_major avg `-1.0919` n `8`; equity avg `0.5226` n `169`; fx avg `-0.0123` n `6`; index avg `0.0135` n `27`; metal avg `-0.076` n `21`; unknown avg `19.5989` n `1227`
- 24h: commodity avg `-0.3602` n `13`; crypto_alt avg `-3.1245` n `240`; crypto_major avg `-4.6691` n `8`; equity avg `2.3934` n `169`; fx avg `-0.0885` n `6`; index avg `0.1512` n `27`; metal avg `0.1139` n `21`; unknown avg `412.3556` n `1018`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1143`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0904`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0805`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0752`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.068`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0677`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0672`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0591`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0573`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `0.0568`, n `668`, weak_sample_signal
