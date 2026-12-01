# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-01T22:37:33.897755+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.07` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0058` n `13`; crypto_alt avg `-0.5969` n `240`; crypto_major avg `-0.5979` n `8`; equity avg `-0.4175` n `168`; fx avg `-0.0032` n `6`; index avg `-0.0259` n `27`; metal avg `-0.0236` n `21`; unknown avg `0.5361` n `1266`
- 1h: commodity avg `-0.0251` n `13`; crypto_alt avg `-0.8193` n `240`; crypto_major avg `-0.8841` n `8`; equity avg `-0.8995` n `168`; fx avg `0.0033` n `6`; index avg `-0.057` n `27`; metal avg `-0.0364` n `21`; unknown avg `146.1669` n `1258`
- 4h: commodity avg `-0.006` n `13`; crypto_alt avg `-1.2446` n `240`; crypto_major avg `-1.0873` n `8`; equity avg `-0.8467` n `168`; fx avg `0.0099` n `6`; index avg `-0.0173` n `27`; metal avg `-0.0226` n `21`; unknown avg `7.1815` n `1210`
- 24h: commodity avg `1.173` n `13`; crypto_alt avg `1.0018` n `240`; crypto_major avg `0.9277` n `8`; equity avg `1.6912` n `168`; fx avg `0.0948` n `6`; index avg `0.2095` n `27`; metal avg `0.0342` n `21`; unknown avg `4.5818` n `1094`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.0851`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0744`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0732`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.066`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0651`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0609`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0604`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0549`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0539`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0485`, n `668`, weak_sample_signal
