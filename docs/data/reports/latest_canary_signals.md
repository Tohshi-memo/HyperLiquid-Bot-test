# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-19T17:37:33.606109+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 1h_index_leads_crypto: score `1.1632` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0107` n `13`; crypto_alt avg `-0.5369` n `240`; crypto_major avg `-0.7881` n `8`; equity avg `-0.1486` n `170`; fx avg `-0.0021` n `6`; index avg `-0.0117` n `27`; metal avg `-0.0056` n `21`; unknown avg `0.2254` n `1282`
- 1h: commodity avg `-0.0164` n `13`; crypto_alt avg `-0.9583` n `240`; crypto_major avg `-1.1858` n `8`; equity avg `-0.1688` n `170`; fx avg `-0.0011` n `6`; index avg `-0.0226` n `27`; metal avg `-0.0171` n `21`; unknown avg `1.5012` n `1264`
- 4h: commodity avg `-0.0112` n `13`; crypto_alt avg `-0.7307` n `240`; crypto_major avg `-0.954` n `8`; equity avg `-0.1754` n `170`; fx avg `0.0123` n `6`; index avg `-0.0301` n `27`; metal avg `-0.0124` n `21`; unknown avg `0.7245` n `1238`
- 24h: commodity avg `-0.1806` n `13`; crypto_alt avg `1.4616` n `240`; crypto_major avg `2.3133` n `8`; equity avg `0.8939` n `170`; fx avg `0.0571` n `6`; index avg `-0.0078` n `27`; metal avg `0.0957` n `21`; unknown avg `25.1927` n `939`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1156`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.088`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0805`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0781`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0748`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.07`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0696`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0676`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0643`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0637`, n `668`, weak_sample_signal
