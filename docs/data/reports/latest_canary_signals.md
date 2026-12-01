# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-01T16:52:26.712026+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_equity_divergence: score `-1.9986` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 4h_index_leads_crypto: score `1.1445` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0895` n `13`; crypto_alt avg `-0.2019` n `240`; crypto_major avg `0.0383` n `8`; equity avg `0.5235` n `168`; fx avg `0.0152` n `6`; index avg `0.0424` n `27`; metal avg `-0.0024` n `21`; unknown avg `3.6314` n `1266`
- 1h: commodity avg `0.0057` n `13`; crypto_alt avg `-0.1808` n `240`; crypto_major avg `-0.2922` n `8`; equity avg `0.4374` n `168`; fx avg `-0.0118` n `6`; index avg `0.0445` n `27`; metal avg `-0.0267` n `21`; unknown avg `6.6018` n `1226`
- 4h: commodity avg `0.7925` n `13`; crypto_alt avg `-0.3326` n `240`; crypto_major avg `-1.0804` n `8`; equity avg `0.9182` n `168`; fx avg `-0.0641` n `6`; index avg `0.0641` n `27`; metal avg `-0.4385` n `21`; unknown avg `2.3992` n `1226`
- 24h: commodity avg `1.1328` n `13`; crypto_alt avg `3.3119` n `240`; crypto_major avg `3.0113` n `8`; equity avg `3.491` n `168`; fx avg `0.0732` n `6`; index avg `0.2982` n `27`; metal avg `0.0362` n `21`; unknown avg `45.1813` n `1098`

## Correlations

- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0825`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0748`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0739`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.073`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0715`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.067`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0668`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0665`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.061`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0478`, n `668`, weak_sample_signal
